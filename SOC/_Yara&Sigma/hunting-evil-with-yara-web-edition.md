## TOPIC
Using Unpac.Me’s **Yara Hunt** feature to run YARA rules against an online malware-submission dataset, demonstrated with a Dharma ransomware detection rule.

## QUICK SHORT DESCRIPTION
Unpac.Me is a malware unpacking platform that lets analysts scan YARA rules against its aggregated malware database. In this section, a Dharma ransomware YARA rule is submitted through **Yara Hunt → New Hunt**, validated, scanned, and matched against historical malware submissions, returning one match with metadata such as first/last seen dates, file type, size, and rule status.

## SUMMARY
This section moves YARA hunting from local memory/disk analysis to an **online malware dataset**:

1. **Unpac.Me overview** – Unpac.Me is described as a malware-unpacking tool that allows YARA rules to be run against its database of malware submissions, making it useful for SOC analysts and malware researchers who lack access to commercial malware datasets.
2. **Example YARA rule** – A `ransomware_dharma` rule is provided with metadata for Dharma ransomware and two hex-pattern strings:
   - `$string_pdb = { 433A5C6372797369735C52656C656173655C5044425C7061796C6F61642E706462 }`
   - `$string_ssss = { 73 73 73 73 73 62 73 73 73 }`
   - Condition: `all of them`
3. **Workflow** – Register for free access, go to **Yara Hunt**, choose **New Hunt**, paste the YARA rule into the rule space, click **Validate**, then **Scan**.
4. **Scan results** – The platform scans malware submissions and returns matches. In the example, it found **1 unpacked malware match** for `ransomware_dharma`.
5. **Result metadata** – The hunt results show status complete, rule validation passed, 100% scan coverage, observed lifespan of 3 years, first seen `21/02/2020`, last seen `13/06/2023`, file type `EXE`, and size `95 KB`.
6. **Takeaway** – Unpac.Me and similar platforms are stepping stones for resource-limited individuals/organizations to improve malware analysis and detection capabilities.

## WHAT I DID
- Reviewed the Unpac.Me Yara Hunt workflow for testing YARA rules against an online malware-submission database.
- Examined the provided `ransomware_dharma` YARA rule, including its metadata, two hex-pattern strings, and `all of them` condition.
- Followed the described steps: register for free access, open **Yara Hunt**, select **New Hunt**, enter the YARA rule, click **Validate**, then click **Scan**.
- Reviewed the scan results: `ransomware_dharma` returned **1 unpacked malware match**.
- Noted the result details: status complete, rule validation passed, scan coverage 100%, observed lifespan 3 years, first seen `21/02/2020`, last seen `13/06/2023`, file type `EXE`, size `95 KB`.

## WHAT I LEARNED
- Unpac.Me’s **Yara Hunt** allows YARA rules to be tested against a large online malware-submission dataset without needing direct access to commercial malware repositories.
- The workflow is straightforward: create a hunt, paste the rule, validate it, then scan.
- Validation before scanning helps confirm the rule is syntactically correct before running it against the dataset.
- Hex-pattern strings in YARA rules can target specific binary artifacts, such as PDB paths and repeated byte sequences associated with Dharma ransomware.
- Scan results can include useful historical metadata: match count, rule status, scan coverage, observed lifespan, first/last seen dates, file type, and file size.
- Online YARA hunting platforms like Unpac.Me are useful for SOC analysts and malware enthusiasts with limited resources to enhance detection and analysis capabilities.