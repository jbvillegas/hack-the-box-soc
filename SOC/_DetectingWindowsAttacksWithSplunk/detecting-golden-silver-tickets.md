## Description/Explanation

This HTB Academy section, **Detecting Windows Attacks with Splunk – Detecting Golden Tickets/Silver Tickets**, explains how attackers forge Kerberos tickets offline to gain unauthorized access, and how defenders detect them in Splunk. A **Golden Ticket** is a forged TGT created using the KRBTGT account's NTLM hash (obtained via DCSync, NTDS.dit, or LSASS memory dump), granting domain-admin-level access with long persistence. A **Silver Ticket** is a forged TGS created using a target service account's hash (e.g., MSSQL, CIFS/SharePoint), granting access only to that specific service/host. Since tickets are forged offline, there are few direct traces of Mimikatz execution, so detection relies on Pass-the-Ticket-style correlation, account-creation/logon correlation (Event 4720 vs. 4624), and anomalous special-privilege assignments (Event 4672). For the section question, identify which "service" the user `Barbi` forged a Silver Ticket for.

## Summary

This section covers **Golden Ticket and Silver Ticket attack mechanics and Splunk-based detection**:

1. **Golden Ticket overview** – Attacker forges a TGT:
   - Extracts the **KRBTGT NTLM hash** via DCSync, NTDS.dit, or LSASS memory dump on the DC.
   - Forges a TGT for an arbitrary user (e.g., `EvilAdmin`) with domain admin privileges (Mimikatz `kerberos::golden`).
   - Injects the forged TGT like a Pass-the-Ticket attack.
   - Very stealthy and persistent — valid until ticket expiry or KRBTGT password reset (twice).

2. **Golden Ticket detection opportunities**:
   - Monitor KRBTGT hash extraction methods: **DCSync**, **NTDS.dit file access**, and **LSASS memory read on the DC** (Sysmon Event ID 10).
   - A Golden Ticket is essentially another ticket for **Pass-the-Ticket detection** — same "4769/4770 without prior 4768" logic applies.

3. **Golden Ticket Splunk search** (Timeframe: `earliest=1690451977 latest=1690452262`):
   ```splunk
   index=main earliest=1690451977 latest=1690452262 source="WinEventLog:Security" user!=*$ EventCode IN (4768,4769,4770) 
   | rex field=user "(?<username>[^@]+)"
   | rex field=src_ip "(\:\:ffff\:)?(?<src_ip_4>[0-9\.]+)"
   | transaction username, src_ip_4 maxspan=10h keepevicted=true startswith=(EventCode=4768)
   | where closed_txn=0
   | search NOT user="*$@*"
   | table _time, ComputerName, username, src_ip_4, service_name, category
   ```

4. **Silver Ticket overview** – Attacker forges a TGS:
   - Extracts the **target service account's NTLM hash** (or the computer account hash for CIFS access) via Mimikatz or credential dumping.
   - Forges a TGS for the specific service (e.g., `CIFS/iis.lab.internal.local`) using Mimikatz (`kerberos::golden` with `/service:CIFS`).
   - Injects the forged TGS like a Pass-the-Ticket attack.
   - Scope limited to the targeted service and the host running it.

5. **Silver Ticket detection opportunities**:
   - No simple indicators; arbitrary users (including non-existent ones) can be used.
   - **Event ID 4720 (A user account was created)** — build a list of newly created users and compare against logged-in users to spot non-existent-account logons.
   - **Event ID 4672 (Special Logon)** — detect anomalously assigned administrative privileges, since Silver Tickets have no permission validation.

6. **Silver Ticket Splunk searches**:

   **Create `users.csv` from Event 4720:**
   ```splunk
   index=main latest=1690448444 EventCode=4720
   | stats min(_time) as _time, values(EventCode) as EventCode by user
   | outputlookup users.csv
   ```
   > `users.csv` can also be downloaded from the module's Resources section and uploaded via **Settings → Lookups → Lookup table files → New Lookup Table File**.

   **Correlate logged-in users against `users.csv` (latest=1690545656):**
   ```splunk
   index=main latest=1690545656 EventCode=4624
   | stats min(_time) as firstTime, values(ComputerName) as ComputerName, values(EventCode) as EventCode by user
   | eval last24h = 1690451977
   | where firstTime > last24h
   ```| eval last24h=relative_time(now(),"-24h@h")```
   | convert ctime(firstTime)
   | convert ctime(last24h)
   | lookup users.csv user as user OUTPUT EventCode as Events
   | where isnull(Events)
   ```
   **Search breakdown**:
   - `EventCode=4624` → successful logons.
   - `stats min(_time) as firstTime, values(ComputerName), values(EventCode) by user` → earliest logon per user.
   - `eval last24h = 1690451977` + `where firstTime > last24h` → restrict to logons after the threshold (commented-out `relative_time(now(),"-24h@h")` is the dynamic alternative).
   - `convert ctime(...)` → epoch → readable time.
   - `lookup users.csv user as user OUTPUT EventCode as Events` → check each user against the created-account list.
   - `where isnull(Events)` → keep users **not** found in `users.csv` (i.e., non-existent/forged accounts logging in).

   **Targeting special privileges assigned to new logons (latest=1690545656):**
   ```splunk
   index=main latest=1690545656 EventCode=4672
   | stats min(_time) as firstTime, values(ComputerName) as ComputerName by Account_Name
   | eval last24h = 1690451977 
   ```| eval last24h=relative_time(now(),"-24h@h") ```
   | where firstTime > last24h 
   | table firstTime, ComputerName, Account_Name 
   | convert ctime(firstTime)
   ```
   - `EventCode=4672` → special privileges assigned to a new logon.
   - Surfaces accounts whose special privileges appeared after the threshold — a Silver/Golden Ticket indicator.

## What I did

- Reviewed **Golden Ticket** mechanics: KRBTGT hash extraction (DCSync / NTDS.dit / LSASS dump) → offline TGT forgery (`Mimikatz kerberos::golden /user:EvilAdmin ...`) → ticket injection.
- Reviewed **Golden Ticket detection**: monitor KRBTGT extraction artifacts (Sysmon Event ID 10 on DC LSASS, DCSync, NTDS.dit access); reuse Pass-the-Ticket 4769/4770-without-4768 correlation.
- Reviewed the Golden Ticket Splunk search using `rex` (username + IPv4 normalization), `transaction username, src_ip_4 maxspan=10h keepevicted=true startswith=(EventCode=4768)`, `where closed_txn=0`, `search NOT user="*$@*"`, and `table`.
- Reviewed **Silver Ticket** mechanics: service account hash extraction → offline TGS forgery for a specific service (e.g., `CIFS/iis.lab.internal.local`) → ticket injection.
- Reviewed **Silver Ticket detection**: arbitrary/non-existent users via Event ID 4720 user list correlation; anomalous privilege assignment via Event ID 4672.
- Reviewed the Splunk searches for `users.csv` creation (`outputlookup`), `4624` logon correlation with `lookup users.csv` + `where isnull(Events)`, and `4672` special-privilege logon detection.
- Noted `users.csv` can be downloaded from the module Resources section and uploaded via **Settings → Lookups → Lookup table files**.
- Noted the commented-out dynamic 24h threshold line: `| eval last24h=relative_time(now(),"-24h@h")`.

## What I learned

- **Golden Tickets** forge a TGT using the KRBTGT hash — granting domain-admin access and long persistence; **Silver Tickets** forge a TGS using a service account hash — limited to one service/host.
- Both are forged **offline**, so Mimikatz execution traces are minimal; detection focuses on the **hash-extraction phase** (DCSync, NTDS.dit, LSASS memory read) and on **ticket-use anomalies**.
- Golden Ticket detection reuses **Pass-the-Ticket** logic: `4769`/`4770` without a preceding `4768` for the same `username` + `src_ip`.
- `transaction username, src_ip_4 maxspan=10h keepevicted=true startswith=(EventCode=4768)` + `where closed_txn=0` isolates tickets whose TGT request was never seen — the forged-ticket artifact.
- `rex field=user "(?<username>[^@]+)"` and `rex field=src_ip "(\:\:ffff\:)?(?<src_ip_4>[0-9\.]+)"` normalize username and IPv4 for reliable grouping.
- `search NOT user="*$@*"` and `user!=*$` filter machine/service account noise.
- **Silver Ticket detection** relies on user-correlation:
  - `EventCode=4720` → build list of legitimately created users via `outputlookup users.csv`.
  - `EventCode=4624` → earliest logon per user → `lookup users.csv` → `where isnull(Events)` → finds logons by users **not** in the created-account list (forged/non-existent accounts).
  - `EventCode=4672` → special privileges assigned to a new logon → finds anomalous admin privilege grants.
- `convert ctime()` converts epoch fields to human-readable timestamps.
- `eval last24h = <epoch>` + `where firstTime > last24h` is a hardcoded time threshold; `relative_time(now(),"-24h@h")` is the dynamic equivalent (commented out in the section).
- `outputlookup` / `inputlookup` / `lookup` are the SPL commands for persisting and using lookup files like `users.csv`.
