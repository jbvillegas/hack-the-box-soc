# Detecting Kerberos Brute Force Attacks

## Description/Explanation

This HTB Academy section, **Detecting Kerberos Brute Force Attacks**, explains how adversaries perform **Kerberos-based user enumeration** by sending AS-REQ messages to the KDC and interpreting the responses to determine valid usernames. A valid username yields a TGT or the error `KRB5KDC_ERR_PREAUTH_REQUIRED`; an invalid username yields `KRB5KDC_ERR_C_PRINCIPAL_UNKNOWN`. By inspecting AS-REP responses, attackers quickly enumerate valid accounts. The section then demonstrates detecting this in Splunk using Zeek Kerberos logs (`bro:kerberos:json`), filtering for failed AS requests that are *not* the expected `KDC_ERR_PREAUTH_REQUIRED` (i.e., invalid-user errors), bucketing into 5-minute windows, counting events and unique clients, and flagging sources with **more than 30 attempts**.

## Summary

This section covers **Kerberos brute force / user enumeration mechanics and Splunk/Zeek detection**:

1. **Kerberos brute force overview**:
   - Adversaries send an **AS-REQ** (Authentication Service Request) to the **KDC** (Key Distribution Center) containing the username they want to validate.
   - The response reveals whether the account exists:
     - **Valid username** → server returns a TGT, or raises `KRB5KDC_ERR_PREAUTH_REQUIRED` (pre-authentication required).
     - **Invalid username** → returns `KRB5KDC_ERR_C_PRINCIPAL_UNKNOWN` in the AS-REP (Authentication Service Response).
   - By examining these responses, attackers enumerate valid usernames.

2. **How it looks on the wire**:
   - Packet captures show **AS-REQ** requests and the corresponding **KRB Error: KRB5KDC_ERR_C_PRINCIPAL_UNKNOWN** responses — repeated failures for non-existent users reveal the enumeration attempt.

3. **Lab access**:
   - Spawn the target, then access Splunk at `https://[Target IP]:8000` → **Search & Reporting**.
   - Optional RDP access:
     ```bash
     xfreerdp /u:htb-student /p:'HTB_@cademy_stdnt!' /v:[Target IP] /dynamic-resolution
     ```
   - All files, logs, and PCAPs are in `/home/htb-student` and `/home/htb-student/module_files`.

4. **Related evidence**:
   - **Directory**: `/home/htb-student/module_files/kerberos_bruteforce`
   - **Splunk Index**: `kerberos_bruteforce`
   - **Splunk Sourcetype**: `bro:kerberos:json`

5. **Detecting Kerberos brute force with Splunk & Zeek logs**:
   ```splunk
   index="kerberos_bruteforce" sourcetype="bro:kerberos:json"
   error_msg!=KDC_ERR_PREAUTH_REQUIRED
   success="false" request_type=AS
   | bin _time span=5m
   | stats count dc(client) as "Unique users" values(error_msg) as "Error messages" by _time, id.orig_h, id.resp_h
   | where count>30
   ```
   **Result**: one event showing `_time`, `id.orig_h`, `id.resp_h`, `count`, `Unique users`, and `Error messages` — the enumerating source, target KDC, attempt volume, and the invalid-user error messages.

   **Search breakdown**:
   - `index="kerberos_bruteforce" sourcetype="bro:kerberos:json"` → Zeek Kerberos logs for the brute force dataset.
   - `error_msg!=KDC_ERR_PREAUTH_REQUIRED` → excludes the "valid user, preauth required" response, leaving invalid-user errors (e.g., `KDC_ERR_C_PRINCIPAL_UNKNOWN`) that indicate enumeration.
   - `success="false"` → only failed authentications.
   - `request_type=AS` → only AS-REQ/AS-REP traffic (initial TGT requests), not TGS requests.
   - `| bin _time span=5m` → 5-minute time buckets.
   - `| stats count dc(client) as "Unique users" values(error_msg) as "Error messages" by _time, id.orig_h, id.resp_h` → per bucket and per source/destination pair: total attempts (`count`), number of distinct client principals attempted (`dc(client)` → "Unique users"), and the distinct error messages seen.
   - `| where count>30` → flag sources with **more than 30 failed AS requests in 5 minutes** as brute force/enumeration.

## What I did

- Reviewed the Kerberos user enumeration technique: AS-REQ with candidate username → interpret AS-REP response.
- Noted the response differences: valid → TGT or `KRB5KDC_ERR_PREAUTH_REQUIRED`; invalid → `KRB5KDC_ERR_C_PRINCIPAL_UNKNOWN`.
- Reviewed the packet-capture view showing AS-REQ requests and `KRB Error: KRB5KDC_ERR_C_PRINCIPAL_UNKNOWN` responses.
- Spawned the target and accessed Splunk at `https://[Target IP]:8000` → **Search & Reporting**.
- Noted optional RDP access and related evidence: `/home/htb-student/module_files/kerberos_bruteforce`, index `kerberos_bruteforce`, sourcetype `bro:kerberos:json`.
- Ran/reviewed the Zeek-based detection query using `error_msg!=KDC_ERR_PREAUTH_REQUIRED`, `success="false"`, `request_type=AS`, `bin _time span=5m`, `stats count dc(client) ... values(error_msg) ... by _time, id.orig_h, id.resp_h`, and `where count>30`.
- Interpreted the result event: enumerating source IP (`id.orig_h`), target KDC (`id.resp_h`), attempt count, number of unique usernames tried, and the error messages.

## What I learned

- **Kerberos user enumeration** exploits the difference in AS-REP responses: `KRB5KDC_ERR_PREAUTH_REQUIRED` (user exists, needs preauth) vs. `KRB5KDC_ERR_C_PRINCIPAL_UNKNOWN` (user does not exist).
- Attackers can validate usernames **without credentials**, purely by reading KDC error codes — making this a stealthy enumeration vector.
- Zeek's `bro:kerberos:json` logs expose `error_msg`, `success`, `request_type`, `client`, `id.orig_h`, and `id.resp_h` — the fields needed for detection.
- Filtering `error_msg!=KDC_ERR_PREAUTH_REQUIRED` is the critical step: it removes the normal "valid user" response and leaves only invalid-user errors, which dominate during enumeration.
- `request_type=AS` scopes the search to initial TGT requests (AS-REQ/AS-REP), avoiding TGS traffic noise.
- `success="false"` focuses on failed authentications.
- `bin _time span=5m` buckets events for windowed analysis.
- `dc(client) as "Unique users"` counts **distinct usernames attempted** — many unique usernames from one source is a strong enumeration signal.
- `values(error_msg)` surfaces the distinct Kerberos error codes seen in each bucket (e.g., `KDC_ERR_C_PRINCIPAL_UNKNOWN`).
- `stats ... by _time, id.orig_h, id.resp_h` groups per source→KDC pair per time window.
- `where count>30` is the threshold — >30 failed AS requests in 5 minutes from one source indicates brute force/enumeration.
- The detection pattern mirrors the other brute-force sections (RDP, SSH): **filter to failure indicators + bin time + count per source/dest + threshold**.
- SPL aliasing with `as "..."` gives human-readable column names (`Unique users`, `Error messages`) in the results table.