# Hunting Evil with YARA (Linux Edition)

## TOPIC
Using YARA against a Linux memory image (`compromised_system.raw`) to hunt WannaCry artifacts, with both standalone `yara` and Volatility’s `yarascan` plugin. The section also covers `-U` single-pattern scanning vs. `-y` rule-file scanning and the question about identifying the process responsible for shadow-volume deletion.

## QUICK SHORT DESCRIPTION
Applying YARA to a captured memory image from a WannaCry-compromised system: scan the raw memory dump directly with `yara`, then use Volatility `yarascan` with either an inline string (`-U`) or a YARA rule file (`-y`) to locate WannaCry strings and attribute them to processes in memory. For the question, use `yarascan` to find the process deleting shadow copies; the answer is `vssadmin.exe`.

## SUMMARY
This activity moves YARA from disk scanning into memory-image forensics on Linux:

1. **Direct YARA memory-image scanning** – Run `yara` against `/home/htb-student/MemoryDumps/compromised_system.raw` using `/home/htb-student/Rules/yara/wannacry_artifacts_memory.yar` and `--print-strings` to find WannaCry indicators such as `tasksche.exe`, the WannaCry kill-switch domain, `mssecsvc.exe`, and `diskpart.exe`.
2. **Volatility `yarascan` with inline pattern (`-U`)** – Search the memory image directly for a single string, e.g. the WannaCry domain `www.iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com`, and observe the owning process, such as `svchost.exe` PID 1576.
3. **Volatility `yarascan` with a rule file (`-y`)** – Apply the full `wannacry_artifacts_memory.yar` rule file to the memory image and attribute matches to processes. The rule uses multiple WannaCry strings and a `3 of them` condition.
4. **Shadow-volume deletion question** – Use `yarascan` to search for shadow-copy deletion artifacts and identify the process responsible. The process is `vssadmin.exe`.

## WHAT I DID
- Connected to the target over SSH as `htb-student` using the provided credentials.
- Confirmed the memory image and rule paths:
  - Memory image: `/home/htb-student/MemoryDumps/compromised_system.raw`
  - YARA rule: `/home/htb-student/Rules/yara/wannacry_artifacts_memory.yar`
- Ran standalone YARA against the memory image:
  ```bash
  yara /home/htb-student/Rules/yara/wannacry_artifacts_memory.yar /home/htb-student/MemoryDumps/compromised_system.raw --print-strings
  ```
  This produced `Ransomware_WannaCry` matches for strings including `tasksche.exe`, `www.iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com`, `mssecsvc.exe`, and `diskpart.exe`.
- Used Volatility `yarascan` with a single inline pattern:
  ```bash
  vol.py -f /home/htb-student/MemoryDumps/compromised_system.raw yarascan -U "www.iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com"
  ```
  The match was attributed to `Process svchost.exe Pid 1576`.
- Used Volatility `yarascan` with the full YARA rule file:
  ```bash
  vol.py -f /home/htb-student/MemoryDumps/compromised_system.raw yarascan -y /home/htb-student/Rules/yara/wannacry_artifacts_memory.yar
  ```
  This also identified `Ransomware_WannaCry` matches in `svchost.exe` PID 1576.
- For Question 1, reviewed the VMware blog on WannaCry shadow-volume deletion and used `yarascan` against the memory image to identify the process responsible for deleting shadows.
- Answer to Question 1: **`vssadmin.exe`**.

## WHAT I LEARNED
- YARA can scan raw memory images directly, not just files on disk, making it useful when the compromised host itself is inaccessible.
- `yara ... --print-strings` shows the exact matched strings and offsets inside the memory image, which helps validate WannaCry indicators.
- Volatility’s `yarascan` plugin integrates YARA into memory forensics and attributes matches to owning processes, such as `svchost.exe` PID 1576.
- `-U` is for a single inline YARA pattern/string, while `-y` is for a full YARA rule file containing one or more rules.
- The `wannacry_artifacts_memory.yar` rule uses multiple WannaCry strings and a `3 of them` condition to reduce false positives.
- WannaCry performs shadow-volume deletion using `vssadmin.exe`, so `yarascan` for shadow-deletion artifacts identifies `vssadmin.exe` as the responsible process.
- Compiling YARA rules with `yarac` to `.yrc` is optional but recommended for performance and rule-content protection when deploying at scale.