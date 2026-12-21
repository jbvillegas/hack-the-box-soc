## TOPIC
Sigma and Sigma Rules: a generic YAML-based signature format for describing log-detection rules that can be converted and used across SIEM, log analytics, EDR, and automation platforms.

## QUICK SHORT DESCRIPTION
Sigma provides a portable, vendor-neutral way for SOC analysts to write detection rules once and translate them into queries for multiple SIEM/log-analysis tools. Rules are written in YAML and contain metadata, a log source definition, detection search identifiers, and a condition. The section covers Sigma’s purpose, use cases, rule structure, value modifiers, list/map search identifiers, condition operators, and rule-development best practices.

## SUMMARY
This section introduces Sigma as a standardized detection-rule format for log-based threat detection:

1. **What Sigma is** – Sigma is a generic signature format for describing detection rules for log analysis and SIEM systems. Rules are typically written in YAML and can be used with various security tools and platforms.
2. **Why it matters** – Sigma rules are portable and compatible with multiple SIEM and log-analysis systems, allowing analysts to write a rule once and reuse it across different platforms. Sigma helps convert IOCs into queries and supports Detection as Code.
3. **Usages of Sigma** – Universal log analytics, community-driven rule sharing, incident response, proactive threat hunting, integration with automation/SOAR tools, customization for specific environments, and gap identification against community rule sets.
4. **How Sigma works** – Sigma expresses patterns in log events in a structured, unified format. The Sigma converter (`sigmac`, now considered obsolete; `pySigma` is increasingly preferred) translates Sigma rules into queries/configurations for tools such as ElasticSearch, QRadar, Splunk, and others.
5. **Sigma rule structure** – A Sigma rule is YAML and includes fields such as:
   - `title`
   - `id` (recommended UUIDv4)
   - `status` (`stable`, `test`, `experimental`, `deprecated`, `unsupported`)
   - `description`
   - `references`
   - `author`
   - `date`
   - `tags`
   - `logsource` with `category`, `product`, `service`
   - `detection` with search identifiers and `condition`
   - `falsepositives`
   - `level`
6. **Example rule** – The section uses a `Potential LethalHTA Technique Execution` rule that detects `mshta.exe` spawned by `svchost.exe`:
   ```yaml
   logsource:
       category: process_creation
       product: windows
   detection:
       selection:
           ParentImage|endswith: '\svchost.exe'
           Image|endswith: '\mshta.exe'
       condition: selection
   ```
7. **Value modifiers** – Modifiers are appended with `|` and can be chained:
   - `contains` – adds wildcards around the value
   - `all` – links list elements with logical AND instead of OR
   - `startswith` – adds wildcard at the end
   - `endswith` – adds wildcard at the beginning
   - `re:` – treats the value as a regular expression
8. **Search identifiers** – Search identifiers can be:
   - **Lists** of strings, matched with logical OR
   - **Lists of maps**, where all map items in a list are linked with OR
   - **Maps** of key/value pairs, where all elements are joined with logical AND
9. **Condition operators** – Conditions define relationships between fields using:
   - Logical `AND`/`OR`
   - `1/all of them`
   - `1/all of search-identifier-pattern`
   - `1/all of search-id-pattern`
   - Negation with `not`
   - Brackets `()` for order of operations
10. **Best practices** – Sigma’s specification repository and Rule Creation Guide contain rule-development best practices and common pitfalls.

## WHAT I DID
- Reviewed the definition and purpose of Sigma as a generic YAML-based detection-rule format for log analysis and SIEM systems.
- Reviewed Sigma’s main advantages: portability, compatibility with multiple SIEM/log-analysis platforms, IOC-to-query conversion, and support for Detection as Code.
- Reviewed the listed usages of Sigma: universal log analytics, community rule sharing, incident response, proactive threat hunting, automation/SOAR integration, environment-specific customization, and gap identification.
- Reviewed how Sigma works, including the role of the Sigma converter (`sigmac`) and the note that `pySigma` is increasingly preferred because `sigmac` is considered obsolete.
- Examined the Sigma rule structure and the example `Potential LethalHTA Technique Execution` rule.
- Reviewed the breakdown of Sigma rule fields: `title`, `id`, `status`, `description`, `references`, `author`, `date`, `tags`, `logsource`, `detection`, `falsepositives`, and `level`.
- Reviewed value modifiers such as `contains`, `all`, `startswith`, `endswith`, and `re:`.
- Reviewed search identifier structures: lists of strings, lists of maps, and maps with key/value pairs.
- Reviewed condition operators and examples for combining search identifiers and filters.
- Noted the reference to Sigma’s specification repository and Rule Creation Guide for best practices.

## WHAT I LEARNED
- Sigma is a vendor-neutral, YAML-based format for writing log-detection rules that can be converted into queries for multiple SIEM and log-analysis platforms.
- The main value of Sigma is portability: write once, convert and use across different tools.
- Sigma rules contain metadata, log source definitions, detection logic, and conditions.
- `logsource` describes where the rule applies, using `category`, `product`, and `service`.
- `detection` contains search identifiers and a `condition` that defines how they relate.
- Value modifiers such as `contains`, `all`, `startswith`, `endswith`, and `re:` change how field values are matched.
- Lists of strings are generally OR-linked; maps are AND-linked; lists of maps are OR-linked.
- Conditions support logical operators, wildcard-based `all of` expressions, negation with `not`, and brackets for grouping.
- Sigma supports Detection as Code and integration with SIEM, EDR, SOAR, and automation workflows.
- `sigmac` is now considered obsolete, and `pySigma` is increasingly the preferred translation option.
- Sigma’s specification repository and Rule Creation Guide are the reference points for rule development best practices and avoiding common pitfalls.