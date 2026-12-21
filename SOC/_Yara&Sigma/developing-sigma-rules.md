## TOPIC
Manual Sigma rule development using Sysmon and Windows Security event logs, including translating Sigma rules into PowerShell queries with `sigmac` and filtering false positives.

## QUICK SHORT DESCRIPTION
This section covers manually crafting Sigma rules for two scenarios: LSASS credential dumping (Sysmon Event ID 10, suspicious `GrantedAccess` flags) and multiple failed NTLM logins (Event ID 4776). It demonstrates using `sigmac` to convert a Sigma rule into a PowerShell `Get-WinEvent` query, executing that query against an `.evtx` file, and applying false-positive filters. The section question asks you to translate `win_defender_threat.yml`, run the resulting PowerShell command against `lab_events_4.evtx`, and identify the malicious driver; the answer is **`mimidrv.sys`**.

## SUMMARY
This section is about **manual Sigma rule development** with hands-on examples:

1. **Example 1: LSASS credential dumping** – A renamed mimikatz binary (`shell.exe`) accesses `lsass.exe` memory, generating Sysmon Event ID 10 with `GrantedAccess: 0x1010`. A Sigma rule detects this by matching `TargetImage|endswith: '\lsass.exe'` and `GrantedAccess|endswith: '0x1010'` under `logsource: category: process_access, product: windows`.
2. **Rule breakdown** – The section explains the fields: `title`, `status`, `description`, `date`, `tags`, `logsource`, `detection`, and `condition`. It emphasizes that `logsource.category: process_access` maps to Sysmon Event ID 10 with Sigma’s default configs.
3. **Using `sigmac` to generate a PowerShell query** – The command  
   `python sigmac -t powershell 'C:\Rules\sigma\proc_access_win_lsass_access.yml'`  
   produces a `Get-WinEvent` query filtering Event ID 10, `TargetImage` containing `\lsass.exe`, and `GrantedAccess` containing `0x1010`.
4. **Executing the query against an `.evtx` file** – Running the generated `Get-WinEvent` command against `C:\Events\YARASigma\lab_events.evtx` successfully identifies the Sysmon Event ID 10 showing `shell.exe` accessing `lsass.exe`.
5. **False-positive reduction** – A robust version of the rule (`proc_access_win_lsass_access_robust.yml`) expands suspicious `GrantedAccess` suffixes and filters known legitimate processes using `filter_optional_*` identifiers and `condition: selection and not 1 of filter_optional_*`.
6. **Example 2: Multiple failed logins from a single source** – Event ID 4776 (NTLM credential validation) is used. The rule counts `TargetUserName` occurrences grouped by `Workstation` and triggers when a workstation has more than three failed logins: `condition: selection2 | count(TargetUserName) by Workstation > 3`.
7. **Rule development resources** – The section points to the Sigma Rule Creation Guide, Sigma Specification, and a series of external articles as the main development references.
8. **Section question answer** – Translating `win_defender_threat.yml` and running the resulting PowerShell query against `lab_events_4.evtx` reveals the malicious driver **`mimidrv.sys`**.

## WHAT I DID
- Reviewed the LSASS credential-dumping scenario using `shell.exe` (renamed mimikatz) and Sysmon Event ID 10 with `GrantedAccess: 0x1010`.
- Examined the Sigma rule structure for the LSASS access rule: `title`, `status`, `description`, `date`, `tags`, `logsource`, `detection`, and `condition`.
- Reviewed how `sigmac` converts a Sigma rule into a PowerShell `Get-WinEvent` query:
  ```powershell
  python sigmac -t powershell 'C:\Rules\sigma\proc_access_win_lsass_access.yml'
  ```
- Reviewed the generated query and its execution against `C:\Events\YARASigma\lab_events.evtx`, which identified the Sysmon Event ID 10 for `shell.exe` accessing `lsass.exe`.
- Reviewed the robust LSASS rule that adds suspicious `GrantedAccess` suffixes and `filter_optional_*` false-positive filters.
- Reviewed the Event ID 4776 rule for multiple failed NTLM logins, including the `count(TargetUserName) by Workstation > 3` condition.
- For the section question, reviewed the workflow: use `sigmac` to translate `win_defender_threat.yml` into a PowerShell command, execute it against `lab_events_4.evtx`, and identify the malicious driver. The answer is **`mimidrv.sys`**.

## WHAT I LEARNED
- Sigma rules can be developed manually for both Sysmon process-access events and Windows Security audit events.
- `logsource.category: process_access` with `product: windows` corresponds to Sysmon Event ID 10 under Sigma’s default configuration.
- `sigmac` can translate a Sigma rule into a platform-specific query, such as a PowerShell `Get-WinEvent` command.
- Generated PowerShell queries can be executed directly against `.evtx` files to validate detections.
- False-positive reduction is critical: the robust LSASS rule uses multiple `filter_optional_*` identifiers and `condition: selection and not 1 of filter_optional_*`.
- Sigma supports aggregation conditions such as `count(TargetUserName) by Workstation > 3` for detecting multiple failed logins from a single source.
- The section question’s malicious driver is **`mimidrv.sys`**, found by translating `win_defender_threat.yml` and running the resulting PowerShell query against `lab_events_4.evtx`.