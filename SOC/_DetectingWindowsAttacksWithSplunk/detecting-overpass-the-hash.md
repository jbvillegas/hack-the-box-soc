# Detecting Overpass-the-Hash with Splunk

## TOPIC
Detecting Overpass-the-Hash (Pass-the-Key) attacks in Splunk by identifying suspicious process network connections to the Domain Controller's Kerberos port (TCP/UDP 88) correlated with Sysmon process creation events, in addition to the Pass-the-Hash detection strategies.

## QUICK SHORT DESCRIPTION
This HTB Academy section, **Detecting Windows Attacks with Splunk – Detecting Overpass-the-Hash**, explains how attackers use stolen NTLM hashes or AES keys to request Kerberos TGTs (instead of authenticating via NTLM), covering both the Mimikatz and Rubeus variants. Mimikatz leaves the same artifacts as Pass-the-Hash and can be detected with the same LSASS-access + `Logon_Type=9` correlation; the Rubeus variant sends an AS-REQ directly to the DC (generating Event ID 4768), so detection shifts to spotting unusual processes connecting to the DC on port 88 using Sysmon EventCode 3 correlated with EventCode 1. For the section question, run the provided Splunk search and identify the malicious process/username.

## SUMMARY

This section covers **Overpass-the-Hash attack mechanics and Splunk-based detection**:

1. **Overpass-the-Hash overview** – Also known as **Pass-the-Key**. Adversaries use stolen password hashes (NTLM hashes or AES keys) to obtain Kerberos TGTs, allowing authentication via Kerberos rather than NTLM. This enables lateral movement and can bypass typical system access controls.

2. **Attack steps**:
   - **Extract hash**: Use Mimikatz to extract the NTLM hash of a logged-in user (requires local admin privileges).
   - **Request TGT**: Use Rubeus to craft a raw AS-REQ for a specified user and request a TGT (e.g., `Rubeus.exe asktgt /user:Administrator /rc4:<hash> /ptt`). This step does **not** require elevated privileges on the host — making it stealthier than Mimikatz Pass-the-Hash.
   - **Submit ticket**: Analogous to Pass-the-Ticket, the attacker submits the requested ticket into the current logon session.

3. **Detection opportunities**:
   - **Mimikatz variant** – Leaves the **same artifacts as Pass-the-Hash** (LSASS memory access + `4624 Logon_Type=9 Logon_Process=seclogo`), so the Pass-the-Hash detection strategies apply unchanged:
     - Correlate Sysmon `EventCode=10` (TargetImage `lsass.exe`, excluding Defender's `MsMpEng.exe`) with Security `EventCode=4624 Logon_Type=9 Logon_Process=seclogo` via `transaction host maxspan=1m`.
   - **Rubeus variant** – Presents a different scenario:
     - Rubeus sends an AS-REQ **directly to the DC**, generating **Event ID 4768 (Kerberos TGT Request)**.
     - Pass-the-Ticket detection mechanisms (4769 without prior 4768) may **not** be effective unless the requested TGT is later used on another host — because a legitimate-looking 4768 is generated.
     - **Key indicator**: communication with the DC (TCP/UDP **port 88**) from an **unusual process** can signal an Overpass-the-Hash attack.

4. **Splunk search demonstrated** (Timeframe: `earliest=1690443407 latest=1690443544`):
   ```splunk
   index=main earliest=1690443407 latest=1690443544 
   source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" 
   (EventCode=3 dest_port=88 Image!=*lsass.exe) OR EventCode=1
   | eventstats values(process) as process by process_id
   | where EventCode=3
   | stats count by _time, Computer, dest_ip, dest_port, Image, process
   | fields - count
   ```
   **Result**: One event showing `_time`, `Computer`, `dest_ip`, `dest_port` (88), `Image`, and `process` — identifying the unusual process making the Kerberos connection to the DC.

   **Search breakdown**:
   - `source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" (EventCode=3 dest_port=88 Image!=*lsass.exe) OR EventCode=1` → pull Sysmon **network connection events** (`EventCode=3`) to **port 88** excluding `lsass.exe` (which legitimately talks Kerberos), **plus** all **process creation events** (`EventCode=1`) so the process info is available for correlation.
   - `| eventstats values(process) as process by process_id` → propagate the `process` field across events sharing the same `process_id`, effectively joining the process-creation event's process name onto the network-connection event.
   - `| where EventCode=3` → keep only the network connection events (now enriched with the process name).
   - `| stats count by _time, Computer, dest_ip, dest_port, Image, process` → aggregate and display key fields.
   - `| fields - count` → hide the count column.

## WHAT I DID
- Reviewed the Overpass-the-Hash (Pass-the-Key) attack flow: extract NTLM hash/AES key via Mimikatz → craft AS-REQ via Rubeus to request a TGT → submit ticket into current logon session.
- Noted the privilege difference: Rubeus TGT request does **not** require elevated privileges, making it stealthier than Mimikatz Pass-the-Hash.
- Reviewed detection for the **Mimikatz variant**: same artifacts as Pass-the-Hash (LSASS access via Sysmon EventCode 10 + Security `4624 Logon_Type=9 Logon_Process=seclogo`, correlated with `transaction host maxspan=1m`).
- Reviewed detection for the **Rubeus variant**: because a legitimate-looking `4768` is generated directly by the AS-REQ to the DC, Pass-the-Ticket detection is weakened; instead, detect unusual processes connecting to the DC on **port 88 (Kerberos)**.
- Reviewed the Splunk search using Sysmon `EventCode=3` (dest_port=88, Image!=*lsass.exe) combined with `EventCode=1`, `eventstats` to correlate `process` by `process_id`, `where EventCode=3`, `stats count by ...`, and `fields - count`.
- Reviewed the section question workflow: execute the provided search and identify the involved ComputerName / process / username.

## WHAT I LEARNED
- Overpass-the-Hash (Pass-the-Key) converts stolen NTLM hashes or AES keys into Kerberos TGTs, so authentication occurs via Kerberos instead of NTLM.
- **Mimikatz variant** ⇒ same detection as Pass-the-Hash: correlate Sysmon EventCode 10 (LSASS access) with Security EventCode 4624 `Logon_Type=9 Logon_Process=seclogo` via `transaction host maxspan=1m`.
- **Rubeus variant** ⇒ generates a real Event ID 4768 (TGT request) on the DC, so Pass-the-Ticket's "4769 without 4768" logic may not catch it unless the TGT is reused on another host.
- The Rubeus variant's practical indicator is **unusual process communication with the DC on TCP/UDP port 88 (Kerberos)**.
- `Image!=*lsass.exe` filters out legitimate LSASS Kerberos traffic so only suspicious processes remain.
- Sysmon **EventCode=3 (Network Connection)** provides `dest_ip`/`dest_port`, and **EventCode=1 (Process Creation)** provides the process name — the two are linked via `process_id`.
- `eventstats values(process) as process by process_id` is the SPL technique used to enrich network events with the process name from the corresponding process-creation event.
- `where EventCode=3` after the `eventstats` keeps only the network-connection rows (now enriched with `process`).
- `stats count by ...` + `fields - count` deduplicates and displays only relevant fields.
- Detection must adapt to the tool used: Mimikatz → LSASS/newcredentials artifacts; Rubeus → direct AS-REQ to DC (port 88 from unusual process).
