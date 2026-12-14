# Dynamic Analysis

## TOPIC
YARA Rule Development and Modification for Malware Detection

## QUICK SHORT DESCRIPTION
Developing and adjusting YARA rules by performing string analysis on a malware sample and replacing placeholder strings in an existing YARA rule so it correctly identifies the target sample.

## SUMMARY
YARA rule development involves identifying unique strings or characteristics within a malware sample and using them to build or refine detection logic. In this activity, the goal was to modify an existing APT17-related YARA rule so that it would detect the `DirectX.dll` sample. The process included:

1. **Environment Access** – SSH into the target HTB Academy system.
2. **String Analysis** – Run `strings` on the `DirectX.dll` sample to identify meaningful DLL references.
3. **Rule Review** – Inspect the existing `apt_apt17_mal_sep17_1.yar` rule to find the placeholder string `X.dll`.
4. **Rule Modification** – Replace `X.dll` with the correct DLL name discovered during string analysis.
5. **Verification** – Confirm the edit and run YARA against `DirectX.dll` to validate the rule.
6. **Detection Validation** – Ensure the modified rule matches the intended sample.

The key finding was that the sample referenced `TSMSISrv.dll`, so the placeholder `X.dll` in the YARA rule needed to be replaced with `TSMSISrv.dll`.

## WHAT I DID
- SSH’d into the target system:
  ```bash
  ssh htb-student@10.129.235.13
  ```
  using the password `HTB_@cademy_stdnt!`.

- Performed string analysis on the sample:
  ```bash
  strings /home/htb-student/Samples/YARASigma/DirectX.dll
  ```

- Reviewed the existing YARA rule:
  ```bash
  cat /home/htb-student/Rules/yara/apt_apt17_mal_sep17_1.yar
  ```
  and located the placeholder:
  ```yara
  $s4 = "\\X.dll" ascii
  ```

- Identified the correct DLL name from the string analysis: `TSMSISrv.dll`.

- Edited the rule using `nano`:
  ```bash
  cd /home/htb-student/Rules/yara
  cp apt_apt17_mal_sep17_1.yar apt_apt17_mal_sep17_1.yar.bak
  nano apt_apt17_mal_sep17_1.yar
  ```
  and changed:
  ```yara
  $s4 = "\\X.dll" ascii
  ```
  to:
  ```yara
  $s4 = "\\TSMSISrv.dll" ascii
  ```

- Verified the change:
  ```bash
  grep -n 'TSMSISrv.dll' apt_apt17_mal_sep17_1.yar
  ```

- Tested the modified rule:
  ```bash
  yara apt_apt17_mal_sep17_1.yar /home/htb-student/Samples/YARASigma/DirectX.dll
  ```

## WHAT I LEARNED
- String analysis is a fundamental step in YARA rule development because it reveals unique artifacts such as DLL names, API references, PDB paths, and other indicators.
- Existing YARA rules often contain placeholders or generic strings that must be tailored to the specific sample or malware family being investigated.
- Small, precise edits — such as replacing `X.dll` with `TSMSISrv.dll` — can make a rule effective against a target sample.
- Verifying rule changes with `grep` and testing with `yara` helps confirm that the modification is correct and that the rule behaves as intended.
- Backing up the original rule before editing is good practice, especially when modifying detection logic in a shared or lab environment.
- YARA rules are highly dependent on accurate indicator selection; a correct string from the sample can significantly improve detection reliability.
