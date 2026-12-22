# Detecting Unconstrained/Constrained Delegation Attacks

## TOPIC
Detecting Unconstrained Delegation and Constrained Delegation attacks in Splunk using PowerShell ScriptBlock logging (Event ID 4104) for recon commands/LDAP filters, Pass-the-Ticket style TGT-reuse detection for Unconstrained Delegation, and Sysmon network-connection correlation (port 88) for Rubeus S4U activity in Constrained Delegation.

## QUICK SHORT DESCRIPTION
This HTB Academy section, **Detecting Windows Attacks with Splunk – Detecting Unconstrained Delegation/Constrained Delegation Attacks**, explains how these two AD delegation features are abused: Unconstrained Delegation causes the DC to embed the user's TGT inside the TGS, so a compromised delegated host can extract and reuse TGTs (Pass-the-Ticket-style); Constrained Delegation lets a service with `msDS-AllowedToDelegateTo` impersonate users to specific SPNs via S4U2self/S4U2proxy (Rubeus `s4u`). Detection uses PowerShell ScriptBlock logs (Event ID 4104) for the discovery LDAP filters (`TrustedForDelegation`, `userAccountControl:...:=524288`, `msDS-AllowedToDelegateTo`), Pass-the-Ticket correlation for TGT reuse, and Sysmon EventCode 3 to port 88 for unusual processes talking to the DC.

## SUMMARY

This section covers **Unconstrained Delegation and Constrained Delegation attack mechanics and Splunk-based detection**:

1. **Unconstrained Delegation overview**:
   - A privilege on User or Computer accounts (`Trust this computer for delegation to any service (Kerberos only)` in IIS properties).
   - Allows a service to authenticate to any resource on behalf of any user.
   - **Attack steps**: find systems with Unconstrained Delegation enabled → gain access to that system → extract TGTs from memory with Mimikatz/Rubeus → reuse them.
   - **Kerberos nuance**: with Unconstrained Delegation, the DC embeds the **user's TGT inside the TGS**; when the user connects to the delegated service, they present both TGS and TGT. The service can later present the user's TGT to authenticate as them to other services.

2. **Unconstrained Delegation detection opportunities**:
   - Monitor PowerShell commands and LDAP search filters used for discovery via **PowerShell ScriptBlock logging (Event ID 4104)** and LDAP request logging.
   - The main goal is retrieving and reusing TGTs → **Pass-the-Ticket detection applies** (4769/4770 without prior 4768).
   - **Splunk search** (Timeframe: `earliest=1690544538 latest=1690544540`):
     ```splunk
     index=main earliest=1690544538 latest=1690544540 source="WinEventLog:Microsoft-Windows-PowerShell/Operational" EventCode=4104 Message="*TrustedForDelegation*" OR Message="*userAccountControl:1.2.840.113556.1.4.803:=524288*" 
     | table _time, ComputerName, EventCode, Message
     ```
     - `EventCode=4104` → PowerShell ScriptBlock logging.
     - `Message="*TrustedForDelegation*"` or `Message="*userAccountControl:1.2.840.113556.1.4.803:=524288*"` → catches LDAP filters used to discover delegation (the UAC bit `524288` / `0x80000` = `TRUSTED_FOR_DELEGATION`).
     - Result: one event showing the scriptblock text that performed the discovery.

3. **Constrained Delegation overview**:
   - Any user/computer account with SPNs set in `msDS-AllowedToDelegateTo` can impersonate any user in the domain **to those specific SPNs only**.
   - Properties show `Trust this user for delegation to specified services only` with services like `CIFS` and `LDAP` listed.
   - **Attack steps**:
     1. Identify systems with Constrained Delegation enabled and the allowed delegation targets (`Get-ADObject`).
     2. Obtain the TGT of the principal (user/computer) — extract from memory (`Rubeus dump`) or request with the principal's hash (`Rubeus asktgt`).
     3. Use the **S4U technique** to impersonate a high-privileged account to the target service (`Rubeus s4u`).
     4. Inject the requested ticket and access targeted services as the impersonated user (e.g., `CIFS` on `dc.lab.internal.local` `C$`).

4. **S4U protocol extensions**:
   - **S4U2self** – a service can obtain a TGS for itself **on behalf of any user** (originally for non-Kerberos auth), e.g., for `Administrator`.
   - **S4U2proxy** – takes a forwardable ticket and requests a TGS to any SPN in `msds-allowedtodelegateto` for the user from S4U2self.
   - Combining S4U2self + S4U2proxy lets an attacker impersonate any user to the SPNs listed in `msDS-AllowedToDelegateTo`.

5. **Constrained Delegation detection opportunities**:
   - Detect PowerShell commands and LDAP requests aimed at discovering vulnerable Constrained Delegation users/computers.
   - Rubeus makes connections to the **Domain Controller on TCP/UDP port 88 (Kerberos)** when requesting the principal's TGT and the S4U TGS → unusual process connecting to port 88 is a signal (same logic as Overpass-the-Hash/Rubeus).

6. **Constrained Delegation Splunk searches**:

   **Leveraging PowerShell logs** (Timeframe: `earliest=1690544553 latest=1690562556`):
   ```splunk
   index=main earliest=1690544553 latest=1690562556 source="WinEventLog:Microsoft-Windows-PowerShell/Operational" EventCode=4104 Message="*msDS-AllowedToDelegateTo*" 
   | table _time, ComputerName, EventCode, Message
   ```
   - Catches scriptblocks containing `msDS-AllowedToDelegateTo` — the LDAP attribute queried during Constrained Delegation discovery.
   - Result: two events showing the ScriptBlock text.

   **Leveraging Sysmon logs** (Timeframe: `earliest=1690562367 latest=1690562556`):
   ```splunk
   index=main earliest=1690562367 latest=1690562556 source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" 
   | eventstats values(process) as process by process_id
   | where EventCode=3 AND dest_port=88
   | table _time, Computer, dest_ip, dest_port, Image, process
   ```
   - `eventstats values(process) as process by process_id` → enrich network-connection events with the process name from the matching process-creation event.
   - `where EventCode=3 AND dest_port=88` → keep only outbound Kerberos connections to the DC.
   - `table _time, Computer, dest_ip, dest_port, Image, process` → display the unusual process (e.g., `Rubeus.exe`) talking to port 88.
   - Result: three events showing `Image` and `process` related to `Rubeus.exe`.

## What I did

- Reviewed **Unconstrained Delegation**: the delegation privilege, the Kerberos flow where the DC embeds the user's TGT into the TGS, and how a compromised host can extract and reuse TGTs.
- Reviewed the **Unconstrained Delegation Splunk search** on PowerShell ScriptBlock logs (`EventCode=4104`) matching `TrustedForDelegation` and the UAC bit `1.2.840.113556.1.4.803:=524288` (TRUSTED_FOR_DELEGATION).
- Noted that Pass-the-Ticket detection applies to Unconstrained Delegation because the goal is TGT retrieval/reuse.
- Reviewed **Constrained Delegation**: `msDS-AllowedToDelegateTo`, the `Trust this user for delegation to specified services only` setting (`CIFS`, `LDAP`), and the four attack steps (discover → get principal TGT → S4U impersonation → inject ticket and access).
- Reviewed the **S4U extensions**: S4U2self (TGS on behalf of any user) and S4U2proxy (TGS to an allowed SPN using the forwardable ticket).
- Reviewed detection for Constrained Delegation: PowerShell/LDAP discovery filters, and Rubeus's DC connections on port 88 (TCP/UDP) surfaced via Sysmon EventCode 3.
- Reviewed the two Constrained Delegation Splunk searches:
  - PowerShell logs: `EventCode=4104 Message="*msDS-AllowedToDelegateTo*"` → two events.
  - Sysmon logs: `eventstats values(process) as process by process_id` + `where EventCode=3 AND dest_port=88` → three events with `Rubeus.exe` as `Image`/`process`.

## What I learned

- **Unconstrained Delegation** is dangerous because the DC embeds the user's **TGT inside the TGS**; a compromised delegated host can extract and reuse that TGT (Pass-the-Ticket-style).
- **Constrained Delegation** limits impersonation to specific SPNs in `msDS-AllowedToDelegateTo`, but S4U2self + S4U2proxy allow impersonating **any user** to those SPNs.
- **S4U2self** lets a service get a TGS for itself on behalf of any user; **S4U2proxy** lets it use that forwardable ticket to get a TGS to an allowed SPN.
- Discovery detection uses **PowerShell ScriptBlock logging (Event ID 4104)** with LDAP filter strings:
  - `TrustedForDelegation` / `userAccountControl:1.2.840.113556.1.4.803:=524288` (UAC bit `0x80000` = TRUSTED_FOR_DELEGATION) for Unconstrained Delegation.
  - `msDS-AllowedToDelegateTo` for Constrained Delegation.
- `Message="*...*"` wildcard matching in SPL is effective for finding scriptblock text.
- Rubeus's TGT/S4U requests generate **TCP/UDP port 88 (Kerberos) connections to the DC**, detectable via **Sysmon EventCode 3**.
- `eventstats values(process) as process by process_id` enriches network-connection events (EventCode 3) with the `process` name from the matching process-creation event (EventCode 1).
- `where EventCode=3 AND dest_port=88` keeps only the Kerberos connections; `Image` and `process` identify the suspicious tool (e.g., `Rubeus.exe`).
- Pass-the-Ticket correlation (4769/4770 without preceding 4768) is the common thread across Golden/Silver Tickets, Unconstrained Delegation, and Overpass-the-Hash (Rubeus).
- Detection strategy: combine **recon discovery** (4104 scriptblocks / LDAP SilkService logs) with **execution** (port 88 connections from unusual processes) and **ticket reuse** (Pass-the-Ticket correlation).