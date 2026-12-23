# Detecting RDP Brute Force Attacks

## Description/Explanation

This HTB Academy section, **Detecting RDP Brute Force Attacks**, introduces RDP brute force as a common initial-access vector where attackers systematically guess passwords against exposed Remote Desktop services. It shows how RDP authentication traffic appears in packet captures (including the RDP username in packet details) and then demonstrates detecting RDP brute force in Splunk by analyzing Zeek `bro:rdp:json` logs. The detection logic bins events into 5-minute windows and flags source IPs generating more than 30 RDP connections to a destination within that window. The section closes by noting that the same brute-force detection principles generalize to other services — the hands-on exercise shifts to detecting **SSH brute forcing**, reinforcing service-discovery and detection-adaptation skills.

## Summary

This section covers **RDP brute force attack concepts and Splunk/Zeek detection**:

1. **RDP brute force overview**:
   - Attackers attempt to log into a Remote Desktop session by systematically guessing passwords until one succeeds.
   - Exploits weak or default passwords commonly used by users.
   - RDP is a favored initial foothold vector.

2. **How RDP traffic looks**:
   - Network packet captures show the RDP session flow: **authentication**, **certificate exchange**, and **connection closure**.
   - The **RDP username** is visible in packet details — useful for identifying attempted usernames during brute force.

3. **Lab access**:
   - Spawn the target, then access Splunk at `https://[Target IP]:8000` → **Search & Reporting**.
   - Optionally RDP into the target with:
     ```bash
     xfreerdp /u:htb-student /p:'HTB_@cademy_stdnt!' /v:[Target IP] /dynamic-resolution
     ```
   - All files, logs, and PCAPs are in `/home/htb-student` and `/home/htb-student/module_files`.

4. **Related evidence**:
   - **Directory**: `/home/htb-student/module_files/rdp_bruteforce`
   - **Splunk Index**: `rdp_bruteforce`
   - **Splunk Sourcetype**: `bro:rdp:json`

5. **Detecting RDP brute force with Splunk & Zeek logs**:
   ```splunk
   index="rdp_bruteforce" sourcetype="bro:rdp:json"
   | bin _time span=5m
   | stats count values(cookie) by _time, id.orig_h, id.resp_h
   | where count>30
   ```
   **Search breakdown**:
   - `index="rdp_bruteforce" sourcetype="bro:rdp:json"` → Zeek RDP JSON logs for the RDP brute force dataset.
   - `| bin _time span=5m` → bucket events into 5-minute windows.
   - `| stats count values(cookie) by _time, id.orig_h, id.resp_h` → count connections per time bucket, grouped by **source IP** (`id.orig_h`) and **destination IP** (`id.resp_h`), while collecting the RDP `cookie` values.
   - `| where count>30` → flag groups with **more than 30 connections in 5 minutes** as brute force.
   - **Result**: two events showing `_time`, `id.orig_h`, `id.resp_h`, `count`, and `cookie` values — the attacking source IP and targeted RDP host.

6. **Generalizing the detection**:
   - Brute-force attacks target services that accept credentials.
   - Attackers may try default username + default password combinations, or perform passive reconnaissance (e.g., observing email formats) to determine a valid username format.
   - This section focuses on RDP brute force, but the **exercise is to detect SSH brute forcing**, which may span Windows hosts.
   - The takeaway is building detection logic that adapts across services — knowing what runs in the organization and adjusting the detection accordingly.

## What I did

- Reviewed the RDP brute force attack concept: systematic password guessing against RDP, exploiting weak/default passwords.
- Reviewed how RDP traffic appears in packet captures — authentication, certificate exchange, connection closure — and noted the RDP username is visible in packet details.
- Spawned the target and accessed Splunk at `https://[Target IP]:8000` → **Search & Reporting**.
- Noted the optional RDP access command using `xfreerdp` with `htb-student` credentials.
- Located related evidence: directory `/home/htb-student/module_files/rdp_bruteforce`, Splunk index `rdp_bruteforce`, sourcetype `bro:rdp:json`.
- Ran/reviewed the Zeek-based Splunk detection query using `bin _time span=5m`, `stats count values(cookie) by _time, id.orig_h, id.resp_h`, and `where count>30`.
- Interpreted the two result events: attacker source IP (`id.orig_h`), target RDP host (`id.resp_h`), connection `count`, and RDP `cookie` values.
- Reviewed the exercise note: apply the same brute-force detection approach to **SSH** brute forcing (potentially across Windows hosts).

## What I learned

- RDP brute force is a common initial-access vector exploiting weak/default passwords; RDP packet captures expose the **username** being attempted during authentication.
- Zeek's RDP logs (`bro:rdp:json`) provide `id.orig_h` (source IP), `id.resp_h` (destination IP), and `cookie` fields suitable for brute-force detection.
- The core SPL pattern for brute-force detection:
  - `bin _time span=5m` → time-bucket the events.
  - `stats count ... by _time, id.orig_h, id.resp_h` → count connections per source/destination per bucket.
  - `where count>30` → threshold to flag high-volume connection attempts as brute force.
- `values(cookie)` collects the RDP cookies seen in each bucket — useful for corroborating repeated session attempts.
- `index="rdp_bruteforce" sourcetype="bro:rdp:json"` shows how to scope a search to a specific dataset and log format.
- The detection logic is **transferable**: the same `bin` + `stats count` + `where count>N` approach applies to **SSH brute forcing** and other credential-accepting services.
- Attackers may use default credentials or perform passive recon (e.g., email format observation) to guess valid usernames — detection should consider both username and connection-volume anomalies.
- Effective detection requires knowing what services run in the organization (service inventory) and adapting thresholds/fields per protocol.
- Splunk can be accessed over **HTTPS** in this lab (`https://[Target IP]:8000`), and RDP access to the target is available via `xfreerdp` for examining local evidence (`/home/htb-student/module_files/rdp_bruteforce`).