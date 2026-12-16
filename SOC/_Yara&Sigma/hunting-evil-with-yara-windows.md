# Hunting Evil with YARA (Windows Edition)

## TOPIC
Using YARA on Windows systems to hunt threats on disk, in live process memory, and within ETW (Event Tracing for Windows) event data using SilkETW.

## QUICK SHORT DESCRIPTION
Applying custom YARA rules with `yara64.exe` to recursively scan the filesystem, enumerate running processes for injected shellcode, and integrate YARA matching into SilkETW collectors for PowerShell and DNS event tracing — plus modifying a memory-detection rule's hex string.

## SUMMARY
This activity moves YARA from static file scanning into live Windows threat hunting across three surfaces:

1. **Disk hunting** – Using a hex-editor (HxD) / `hexdump` to extract unique byte patterns (PDB path, repetitive string) from `dharma_sample.exe`, building a YARA rule with hex strings, and scanning `C:\Samples\YARASigma` recursively to identify other Dharma ransomware samples.
2. **Memory hunting** – Running `htb_sample_shell.exe`, which injects Metasploit meterpreter shellcode into `cmdkey.exe`, then piping `Get-Process` into `yara64.exe` to scan every PID for the shellcode rule; confirming the hit on the injected child PID and dumping matched strings with `--print-strings`.
3. **ETW hunting** – Using **SilkETW** with `-y` (YARA rules folder) and `-yo Matches` to tag PowerShell script-block events and DNS client events against rules for "Hello from PowerShell" and the Wannacry kill-switch domain.

The question required inspecting `C:\Rules\yara\shell_detector.yar`, locating the `$sandbox` placeholder, and replacing it with the hex bytes of the "Sandbox detected" string from `shell.exe` so the rule detects the message in process memory.

## WHAT I DID
- RDP'd into `10.129.111.168` as `htb-student` (password `HTB_@cademy_stdnt!`).
- Opened **HxD** and inspected `dharma_sample.exe`, finding the hex for `C:\crysis\Release\PDB\payload.pdb` and the `sssssbsss` string, then reviewed/validated the `dharma_ransomware.yar` rule.
- Ran YARA recursively against the sample directory:
  ```powershell
  yara64.exe -s C:\Rules\yara\dharma_ransomware.yar C:\Samples\YARASigma\ -r 2>$null
  ```
  confirming matches on `dharma_sample.exe`, `check_updates.exe`, `microsoft.com`, `KB5027505.exe`, and `pdf_reader.exe`.
- Executed `.\htb_sample_shell.exe`, observing the parent process (PID 7972), child process `cmdkey.exe` (PID 9084), shellcode write address, and remote thread creation.
- Scanned all live processes for meterpreter shellcode:
  ```powershell
  Get-Process | ForEach-Object { "Scanning with Yara for meterpreter shellcode on PID "+$_.id; & "yara64.exe" "C:\Rules\yara\meterpreter_shellcode.yar" $_.id }
  ```
  which flagged **PID 9084** (and PID 7972), then verified with:
  ```powershell
  yara64.exe C:\Rules\yara\meterpreter_shellcode.yar 9084 --print-strings
  ```
- Used **SilkETW** to apply YARA rules to ETW data:
  ```powershell
  .\SilkETW.exe -t user -pn Microsoft-Windows-PowerShell -ot file -p ./etw_ps_logs.json -l verbose -y C:\Rules\yara -yo Matches
  ```
  and triggered a match by running `Invoke-Command -ScriptBlock {Write-Host "Hello from PowerShell"}`.
- Repeated the same for DNS:
  ```powershell
  .\SilkETW.exe -t user -pn Microsoft-Windows-DNS-Client -ot file -p ./etw_dns_logs.json -l verbose -y C:\Rules\yara -yo Matches
  ```
  and triggered matches by pinging the Wannacry domain `iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com`.
- For the question, studied `C:\Rules\yara\shell_detector.yar`, extracted the hex bytes of "Sandbox detected" from `shell.exe` in HxD, and replaced the `$sandbox` placeholder with:
  ```yara
  $sandbox = { 53616E64626F78206465746563746564 }
  ```
- Encountered a PowerShell redirection error when running `2>nul` (CMD syntax) and corrected it to `2>$null`:
  ```powershell
  yara64.exe -s C:\Rules\yara\shell_detector.yar C:\Samples\MalwareAnalysis -r 2>$null
  ```

## WHAT I LEARNED
- YARA hex strings (`{ ... }`) let rules match raw bytes, including non-printable sequences and patterns that survive string-encoding differences, making them effective for packed binaries and shellcode.
- Recursive scanning (`-r`) with `-s` (print matching strings) quickly clusters related samples on disk based on shared PDB paths and unique byte patterns.
- YARA can scan **live process memory** by passing a PID; enumerating PIDs with `Get-Process | ForEach-Object` gives a lightweight memory-hunting loop, and the injected child process is reliably flagged.
- Process injection artifacts (parent/child PIDs, shellcode address, remote thread) map directly to which PID YARA matches — reinforcing memory scanning as a detection method for fileless/injected payloads.
- **SilkETW** extends YARA beyond files/processes to ETW event streams; `-y` + `-yo Matches` turns YARA rules into real-time tags for PowerShell script blocks and DNS queries, enabling detection of encoded command strings and known C2/kill-switch domains.
- `yara64.exe` cannot attach to certain protected/system processes (0, 416, etc.), producing `can not attach to process` errors — expected and non-fatal.
- PowerShell redirection differs from CMD: `2>nul` causes an `Out-File` device error, while `2>$null` correctly suppresses stderr. (Important when following CMD-style examples inside PowerShell.)
