## Topic

Detecting Kerberoasting and AS/REProasting

## Description/Explanation

This HTB Academy section, **Hunting with Sigma in Splunk**, demonstrates how to translate Sigma YAML detection rules into Splunk Processing Language (SPL) queries using `sigmac` and execute them in Splunk's **Search & Reporting** application. It highlights Sigma's portability as a SIEM "Rosetta Stone," allowing one rule to be converted into formats like SPL for different SIEMs. Two worked examples are shown — detecting LSASS memory dumping via `comsvcs.dll`/`rundll32`, and detecting `notepad.exe` spawning suspicious child processes — followed by the section question, which requires translating `file_event_win_app_dropping_archive.yml` into SPL, running it in Splunk, and submitting the returned event's `TargetFilename` value.

## Summary

This section covers **Sigma-to-Splunk query translation and validation**:

1. **Sigma as a SIEM "Rosetta Stone"** – Sigma abstracts away SIEM-specific query languages, allowing one rule to be translated into formats such as SPL.
2. **Example 1: MiniDump function abuse (LSASS dump via comsvcs.dll)** – The rule `proc_access_win_lsass_dump_comsvcs_dll.yml` is translated using:
   ```powershell
   python sigmac -t splunk C:\Tools\chainsaw\sigma\rules\windows\process_access\proc_access_win_lsass_dump_comsvcs_dll.yml -c .\config\splunk-windows.yml
   ```
   This produces the SPL query:
   ```spl
   (TargetImage="*\\lsass.exe" SourceImage="C:\\Windows\\System32\\rundll32.exe" CallTrace="*comsvcs.dll*")
   ```
   Submitting this in Splunk's **Search & Reporting** app successfully detects MiniDump abuse against LSASS memory.
3. **Example 2: Notepad spawning suspicious child processes** – The rule `proc_creation_win_notepad_susp_child.yml` is translated with:
   ```powershell
   python sigmac -t splunk C:\Rules\sigma\proc_creation_win_notepad_susp_child.yml -c .\config\splunk-windows.yml
   ```
   This produces an SPL query matching `ParentImage="*\\notepad.exe"` with child images including `powershell.exe`, `pwsh.exe`, `cmd.exe`, `mshta.exe`, `cscript.exe`, `wscript.exe`, `taskkill.exe`, `regsvr32.exe`, `rundll32.exe`, and `calc.exe`.
4. **Config file customization** – The section notes that analysts frequently need to modify Sigma's config files inside `C:\Tools\sigma-0.21\tools\config` so the generated SIEM queries are readily usable.
5. **Section question workflow** – Translate `C:\Rules\sigma\file_event_win_app_dropping_archive.yml` into Splunk SPL with `sigmac`, run the resulting query in Splunk at `http://[Target IP]:8000` → **Search & Reporting**, and extract the `TargetFilename` value from the returned event.

## What I did

- Reviewed how `sigmac` translates Sigma rules into Splunk SPL using `-t splunk` and the Splunk config `-c .\config\splunk-windows.yml`.
- Reviewed Example 1: translating `proc_access_win_lsass_dump_comsvcs_dll.yml` and validating the resulting SPL query in Splunk to detect LSASS memory dumping via `rundll32.exe` and `comsvcs.dll`.
- Reviewed Example 2: translating `proc_creation_win_notepad_susp_child.yml` and validating the resulting SPL query in Splunk to detect `notepad.exe` spawning suspicious child processes.
- Noted the need to sometimes adjust Sigma config files in `C:\Tools\sigma-0.21\tools\config` for environment-specific SIEM compatibility.
- For Question 1, reviewed the workflow: run `sigmac -t splunk` against `C:\Rules\sigma\file_event_win_app_dropping_archive.yml` with the Splunk Windows config, paste the generated SPL into Splunk's **Search & Reporting** app, and read the `TargetFilename` field from the matching event.

## What I learned

- Sigma rules can be translated into Splunk SPL using `sigmac -t splunk <rule.yml> -c .\config\splunk-windows.yml`.
- `sigmac` outputs a ready-to-use SPL query that can be pasted directly into Splunk's **Search & Reporting** application.
- The Splunk config file (`splunk-windows.yml`) is critical for mapping Sigma fields to Windows/Splunk event fields.
- Sigma's field abstractions (e.g., `TargetImage`, `SourceImage`, `ParentImage`, `Image`, `CallTrace`) translate cleanly into Splunk field searches.
- Sigma config files often require tuning depending on the SIEM and log source; this is expected in real-world deployments.
- The section question requires translating `file_event_win_app_dropping_archive.yml` to SPL, executing it in Splunk, and extracting the `TargetFilename` value from the returned event.