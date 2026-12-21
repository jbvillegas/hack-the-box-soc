## TOPIC
Using Chainsaw to hunt through Windows Event Logs (`.evtx`) with Sigma rules, including the `hunt` command syntax, the role of mapping files, and troubleshooting missing field mappings.

## QUICK SHORT DESCRIPTION
Chainsaw is a fast forensic tool that applies Sigma rules (and custom Chainsaw rules) against one or more EVTX files without needing a SIEM. The section demonstrates `chainsaw hunt` with Sigma rules, a `--mapping` file that tells Chainsaw which event log fields map to Sigma fields, and how a missing mapping field (e.g., `NewProcessName`) can cause a rule to return zero detections. Example hunts cover failed NTLM logins (Event 4776) and abnormally long PowerShell command lines (Event 4688). For the section question, run Chainsaw with the Defender-exclusions Sigma rule against `lab_events_5.evtx` and read the excluded directory from the output.

## SUMMARY
This section covers **Sigma-based log hunting with Chainsaw**:

1. **Why Chainsaw** – When time is critical and there is no SIEM, Sigma rules combined with tools like Chainsaw and Zircolite let analysts scan multiple EVTX files concurrently and efficiently.
2. **Chainsaw basics** – Chainsaw supports `dump`, `hunt`, `lint`, `search`, and `analyse` commands. `hunt` uses detection rules; `search` does keyword/field searches. The binary is at `C:\Tools\chainsaw\chainsaw_x86_64-pc-windows-msvc.exe`.
3. **Example 1: Failed NTLM logins (Event 4776)** – Running:
   ```powershell
   .\chainsaw_x86_64-pc-windows-msvc.exe hunt C:\Events\YARASigma\lab_events_2.evtx -s C:\Rules\sigma\win_security_susp_failed_logons_single_source2.yml --mapping .\mappings\sigma-event-logs-all.yml
   ```
   successfully detects 5 failed logins against `NOUSER` from workstation `FS01` (`Status: 0xc0000064`).
4. **Parameters explained** – `-s` specifies a Sigma rule file or directory; `--mapping` specifies the mapping file that tells Chainsaw which EVTX fields correspond to Sigma fields.
5. **Example 2: Abnormally long PowerShell command line (Event 4688)** – A Sigma rule (`proc_creation_win_powershell_abnormal_commandline_size.yml`) checks `EventID: 4688`, `NewProcessName|endswith` PowerShell/cmd, `CommandLine|contains` powershell/pwsh, and `CommandLine|re: '.{1000,}'`, with `condition: selection and selection_powershell and selection_length`.
6. **Zero detections due to mapping** – The first run against `lab_events_3.evtx` returned **0 detections** because the `NewProcessName` field was missing from `sigma-event-logs-all.yml`. This does not mean the rule is flawed; the mapping was incomplete.
7. **Fixed mapping** – Using `sigma-event-logs-all-new.yml`, which adds `NewProcessName`, produced **3 detections** of unusually long PowerShell command lines in `lab_events_3.evtx`.
8. **Key lesson** – Configuration/mapping is critical when using or translating Sigma rules; a missing field mapping can silently suppress valid detections.
9. **Section question** – Use Chainsaw with `posh_ps_win_defender_exclusions_added.yml` against `lab_events_5.evtx` and enter the excluded directory from the detection output.

## WHAT I DID
- Reviewed Chainsaw’s purpose and command set (`dump`, `hunt`, `lint`, `search`, `analyse`).
- Reviewed the `hunt` command syntax with `-s` for Sigma rules and `--mapping` for the field mapping file.
- Reviewed Example 1: hunting failed NTLM logins (Event 4776) in `lab_events_2.evtx` with `win_security_susp_failed_logons_single_source2.yml`, which returned 1 detection (5 failed logins for `NOUSER` on `FS01`).
- Reviewed Example 2: hunting abnormally long PowerShell command lines (Event 4688) in `lab_events_3.evtx` with `proc_creation_win_powershell_abnormal_commandline_size.yml`.
- Observed that the first run returned 0 detections because `NewProcessName` was missing from the mapping file.
- Observed that re-running with `sigma-event-logs-all-new.yml` produced 3 detections.
- For the section question, reviewed the workflow: run Chainsaw with `posh_ps_win_defender_exclusions_added.yml` against `lab_events_5.evtx`, inspect the Event Data/CommandLine output, and extract the excluded directory.

## WHAT I LEARNED
- Chainsaw applies Sigma rules directly to EVTX files without a SIEM and can scan multiple logs concurrently.
- `chainsaw hunt <evtx> -s <sigma-rule-or-dir> --mapping <mapping.yml>` is the core command for Sigma-based hunting.
- The `--mapping` file is critical: it maps EVTX field names to Sigma field names. A missing mapping field can cause a valid rule to return zero detections.
- Sigma rules using fields like `NewProcessName` require those fields to be present in the mapping file for Chainsaw to match them.
- Event 4776 detections can reveal multiple failed NTLM logins from a single workstation and different usernames.
- Event 4688 detections with a regex length condition (`CommandLine|re: '.{1000,}'`) can identify heavily encoded or obfuscated PowerShell command lines.
- Always verify mapping configuration before concluding a rule is ineffective; a zero-detection result may be a mapping issue, not a rule logic issue.
- For the section question, the excluded directory is obtained by running Chainsaw with `posh_ps_win_defender_exclusions_added.yml` against `lab_events_5.evtx` and reading the `CommandLine`/Event Data field (typically an `Add-MpPreference -ExclusionPath` value).