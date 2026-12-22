# Detecting Pass-the-Ticket with Splunk

## TOPIC
Detecting Pass-the-Ticket (PtT) attacks in Splunk by identifying Kerberos service ticket requests (Event IDs 4769/4770) that occur without a prior TGT request (Event ID 4768) from the same user and source IP, using SPL transaction grouping.

## QUICK SHORT DESCRIPTION
This HTB Academy section, **Detecting Windows Attacks with Splunk – Detecting Pass-the-Ticket**, explains how attackers use Mimikatz/Rubeus to extract and inject valid Kerberos TGT/TGS tickets to move laterally without passwords, how this produces a *partial* Kerberos authentication flow (missing the initial 4768 TGT request), and how to detect it in Splunk by finding 4769/4770 events that lack a preceding 4768 for the same `username` + `src_ip`. For the section question, run the provided Splunk search and submit the missing username from the list `Administrator, _`.

## SUMMARY

This section covers **Pass-the-Ticket attack mechanics and Splunk-based detection**:

1. **Pass-the-Ticket overview** – PtT is a lateral movement technique that abuses Kerberos TGT and TGS tickets instead of NTLM hashes. The attacker:
   - Gains admin access to a system.
   - Uses Mimikatz or Rubeus to extract valid TGT/TGS tickets from memory (e.g., Rubeus `triage`/`dump` shows a TGT for `Administrator@LAB.INTERNAL.LOCAL`).
   - Submits the extracted ticket into the current logon session (`Rubeus.exe ptt /ticket:<base64>`).
   - Authenticates to other systems without knowing plaintext passwords (`klist` shows the injected ticket).

2. **Kerberos authentication process (normal flow)**:
   - Client requests TGT from KDC → KDC issues TGT.
   - Client requests TGS (TGS-REQ) using the TGT → KDC issues TGS.
   - Client presents TGS to the target server.

3. **Related Windows Security Events**:
   - `4648` – Explicit credential logon attempt
   - `4624` – Successful logon
   - `4672` – Special privileges assigned
   - `4768` – Kerberos TGT request
   - `4769` – Kerberos service ticket (TGS) request
   - `4770` – Kerberos service ticket renewed
   - `4771` – Kerberos pre-authentication failed

4. **Detection opportunities**:
   - **Partial Kerberos flow**: When an attacker injects a TGT, the KDC never saw an initial `4768` from that system. So look for `4769`/`4770` **without a prior `4768`** from the same system/user within a time window.
   - **Mismatch between Service/Host IDs in 4769 and actual Source/Destination IPs in Sysmon Event ID 3** – several legitimate mismatches exist, but unusual hostnames/services warrant investigation.
   - **4771 mismatches** – e.g., `Pre-Authentication type 2` (Encrypted Timestamp) with `Failure Code 0x18` (pre-auth info invalid) indicates an AS-REQ whose encrypted timestamp the KDC couldn't decrypt (common with injected TGS tickets).
   - **Context is vital**: 4769/4770/4771 alone generate many false positives; correlate with user/system behavior patterns.

5. **Splunk search demonstrated** (Timeframe: `earliest=1690392405 latest=1690451745`):
   ```splunk
   index=main earliest=1690392405 latest=1690451745 source="WinEventLog:Security" user!=*$ EventCode IN (4768,4769,4770) 
   | rex field=user "(?<username>[^@]+)"
   | rex field=src_ip "(\:\:ffff\:)?(?<src_ip_4>[0-9\.]+)"
   | transaction username, src_ip_4 maxspan=10h keepevicted=true startswith=(EventCode=4768)
   | where closed_txn=0
   | search NOT user="*$@*"
   | table _time, ComputerName, username, src_ip_4, service_name, category
   ```
   **Result**: Two events on `2023-07-27`, Computer `DC01.corp.local`, Users: `Administrator` and another user, Source IP `10.10.0.100`, Service name `krbtgt`, Category `Kerberos Service Ticket Operations`.

   **Search breakdown**:
   - `source="WinEventLog:Security" user!=*$ EventCode IN (4768,4769,4770)` → Security log, exclude machine accounts (`$`-ending users), keep Kerberos ticket events.
   - `| rex field=user "(?<username>[^@]+)"` → extract `username` before `@`.
   - `| rex field=src_ip "(\:\:ffff\:)?(?<src_ip_4>[0-9\.]+)"` → normalize IPv4-mapped IPv6 `src_ip` to `src_ip_4`.
   - `| transaction username, src_ip_4 maxspan=10h keepevicted=true startswith=(EventCode=4768)` → group events per user+IP; transactions must begin with a 4768 (TGT request). `keepevicted=true` retains events that never formed a complete transaction; `maxspan=10h` bounds grouping.
   - `| where closed_txn=0` → keep only **open** transactions (i.e., 4769/4770 events with **no** starting 4768) — the PtT indicator.
   - `| search NOT user="*$@*"` → filter out machine/service accounts ending in `$@`.
   - `| table _time, ComputerName, username, src_ip_4, service_name, category` → display key fields.

## WHAT I DID
- Reviewed the Pass-the-Ticket attack flow: extract TGT/TGS via Mimikatz/Rubeus → inject into logon session (`Rubeus ptt`) → authenticate to remote resources without passwords.
- Reviewed the normal Kerberos authentication flow (TGT request → TGS request → service presentation) and the related Windows Security Event IDs (`4648`, `4624`, `4672`, `4768`, `4769`, `4770`, `4771`).
- Understood the key detection insight: PtT produces a **partial Kerberos flow** — a `4769`/`4770` with no preceding `4768` from the same user/IP.
- Reviewed the Splunk search using `rex` (username + IPv4 normalization), `transaction` (grouping by `username, src_ip_4` starting with `4768`, `maxspan=10h`, `keepevicted=true`), `where closed_txn=0`, `search NOT user="*$@*"`, and `table`.
- Reviewed alternative detection ideas: mismatches between 4769 Service/Host IDs and Sysmon Event ID 3 IPs, and `4771` Pre-Auth type vs. Failure Code mismatches.
- Reviewed the section question workflow: execute the provided search and submit the missing username from `Administrator, _`.

## WHAT I LEARNED
- Pass-the-Ticket uses valid Kerberos TGT/TGS tickets (extracted from memory) rather than NTLM hashes, making it harder to detect via credential-based signals.
- The **defining detection signal** is an incomplete Kerberos flow: a TGS request (`4769`) or renewal (`4770`) with **no prior TGT request (`4768`)** for the same `username` and source IP.
- `rex` is used to normalize the `user` field (strip `@domain` into `username`) and the `src_ip` field (strip `::ffff:` IPv4-mapped IPv6 prefix into `src_ip_4`) so grouping works reliably.
- `transaction username, src_ip_4 maxspan=10h keepevicted=true startswith=(EventCode=4768)` groups per user+IP and defines the **start** event as a TGT request.
- `where closed_txn=0` isolates **open** transactions — those that never saw a starting 4768 — which is the PtT artifact.
- `keepevicted=true` is essential to retain events that don't form a complete transaction (the very events we want).
- `search NOT user="*$@*"` removes machine/service account noise (accounts ending with `$@domain`).
- Context and behavioral correlation are critical; 4769/4770/4771 alone produce false positives and must be combined with user/system behavior and other signals (4771 pre-auth mismatches, 4769/IP mismatches).
- Accurate detection requires understanding the Kerberos protocol flow and mapping the missing step to an event-log absence.

