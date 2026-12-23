# Detecting DCSync/DCShadow with Splunk

## TOPIC
Detecting DCSync and DCShadow attacks in Splunk by monitoring Active Directory replication abuse: Event ID 4662 (`DS-Replication-Get-Changes` GUID / "Replicating Directory Changes") for DCSync, and Event ID 4742 (computer account change) with a newly appended Global Catalog ServicePrincipalName (`GC/...`) for DCShadow.

## QUICK SHORT DESCRIPTION
This HTB Academy section, **Detecting Windows Attacks with Splunk – Detecting DCSync/DCShadow**, explains how attackers abuse the Directory Replication permission to dump AD password hashes (DCSync via Mimikatz `DRSGetNCChanges`) or to register a rogue DC and silently modify AD objects (DCShadow). Detection relies on Event ID 4662 (Object Access, requires DS Access audit policy enabled) filtered for the `DS-Replication-Get-Changes` GUID `{1131f6aa-9c07-11d1-f79f-00c04fc2dcd2}` / "Replicating Directory Changes", and Event ID 4742 for a Global Catalog SPN (`GC/...`) added to a computer object. For the section question, replace the placeholder `XX` in the DCShadow `rex` regex with the correct SPN prefix — which is **`GC`** (so the regex matches `GC/hostname...`).

## SUMMARY

This section covers **DCSync and DCShadow attack mechanics and Splunk-based detection**:

1. **DCSync overview**:
   - Abuses the **Replicating Directory Changes** permission normally granted to domain controllers.
   - Members of **Administrators, Domain Admins, Enterprise Admins**, or DC computer accounts can execute DCSync.
   - **Attack steps**:
     1. Gain admin access to a domain-joined system (or escalate privileges).
     2. Use Mimikatz to request replication data via the **`DRSGetNCChanges`** interface, mimicking a legitimate DC.
     3. Extract current and historical password hashes (e.g., `krbtgt`, Administrators).
     4. Use the hashes to forge Golden/Silver Tickets or perform Pass-the-Hash / Overpass-the-Hash.

2. **DCSync detection opportunities**:
   - `DS-Replication-Get-Changes` operations are logged as **Event ID 4662**, but **an additional Audit Policy must be enabled** (not default): `Computer Configuration → Windows Settings → Security Settings → Advanced Audit Policy Configuration → DS Access`.
   - Event 4662 contains only GUIDs, so filter for the GUID **`{1131f6aa-9c07-11d1-f79f-00c04fc2dcd2}`** (= `DS-Replication-Get-Changes`), or the human-readable string **`Replicating Directory Changes`** in the `Message` field.

3. **DCSync Splunk search** (Timeframe: `earliest=1690544278 latest=1690544280`):
   ```splunk
   index=main earliest=1690544278 latest=1690544280 EventCode=4662 Message="*Replicating Directory Changes*"
   | rex field=Message "(?P<property>Replicating Directory Changes.*)"
   | table _time, user, object_file_name, Object_Server, property
   ```
   **Result**: three events showing `_time`, `user`, `object_file_name`, `Object_Server`, and the extracted `property` (`Replicating Directory Changes...`).

   **Search breakdown**:
   - `EventCode=4662 Message="*Replicating Directory Changes*"` → Object Access events (4662) whose message references the replication permission.
   - `rex field=Message "(?P<property>Replicating Directory Changes.*)"` → extracts the full "Replicating Directory Changes..." property text into a `property` field.
   - `table _time, user, object_file_name, Object_Server, property` → displays who performed the replication request, the target object, and the DC.

4. **DCShadow overview**:
   - An advanced technique that **registers a rogue Domain Controller** to make unauthorized AD object changes **without generating standard security logs**, using the Directory Replicator permission.
   - Allows persistence and manipulation (e.g., adding a user to Domain Admins) with minimal logging.
   - Registering a rogue DC requires **creating new `server` and `nTDSDSA` objects in the Configuration partition** of the AD schema — requires **Administrator privileges (Domain/DC local) or the KRBTGT hash**.
   - **Attack steps**:
     1. Gain admin access / escalate privileges.
     2. Register a rogue DC (Directory Replicator permission) and modify AD objects (e.g., change `primaryGroupID` to add a user to Domain Admins).
     3. Trigger replication with legitimate DCs to propagate the changes.
     4. Unregister the rogue DC.

5. **DCShadow detection opportunities**:
   To emulate a DC, DCShadow must make specific AD modifications:
   - **Add a new `nTDSDSA` object** (Configuration partition).
   - **Append a Global Catalog ServicePrincipalName to the computer object**.
   - **Event ID 4742 (Computer account was changed)** logs changes to computer objects, including `ServicePrincipalName`.

6. **DCShadow Splunk search** (Timeframe: `earliest=1690623888 latest=1690623890`):
   ```splunk
   index=main earliest=1690623888 latest=1690623890 EventCode=4742 
   | rex field=Message "(?P<gcspn>XX/[a-zA-Z0-9\.\-/]+)" 
   | table _time, ComputerName, Security_ID, Account_Name, user, gcspn 
   | search gcspn=*
   ```
   **Result**: two events showing `_time`, `ComputerName`, `Security_ID`, `Account_Name`, `user`, and the extracted `gcspn`.

   **Search breakdown**:
   - `EventCode=4742` → computer account change events.
   - `rex field=Message "(?P<gcspn>XX/[a-zA-Z0-9\.\-/]+)"` → extracts the newly added Global Catalog SPN. **`XX`** is a placeholder for the actual SPN prefix — which is **`GC`** (Global Catalog SPN format: `GC/hostname.domain`).
   - `table _time, ComputerName, Security_ID, Account_Name, user, gcspn` → display key fields.
   - `search gcspn=*` → keep only events where a GC SPN was actually found (i.e., where the regex matched), filtering out normal 4742 events.

## WHAT I DID
- Reviewed **DCSync**: the Replicating Directory Changes permission, who can perform it (Administrators/Domain Admins/Enterprise Admins/DC accounts), the `DRSGetNCChanges` interface, and downstream uses (Golden/Silver Tickets, PtH, Overpass-the-Hash).
- Reviewed **DCSync detection**: Event ID 4662 requires **DS Access audit policy** to be enabled; filter for the GUID `{1131f6aa-9c07-11d1-f79f-00c04fc2dcd2}` / `Replicating Directory Changes`.
- Reviewed the DCSync Splunk search using `EventCode=4662 Message="*Replicating Directory Changes*"`, `rex` to extract `property`, and `table`.
- Reviewed **DCShadow**: rogue DC registration (new `server` + `nTDSDSA` objects in Configuration partition), appending a **Global Catalog SPN** to a computer object, propagation via replication, and unregistration.
- Reviewed **DCShadow detection**: Event ID 4742 (Computer account was changed) includes `ServicePrincipalName` changes; look for GC SPN additions.
- Reviewed the DCShadow Splunk search using `EventCode=4742`, `rex` with the `gcspn` pattern (`XX/[a-zA-Z0-9\.\-/]+`), `table`, and `search gcspn=*`.
- Identified that `XX` in the regex must be replaced with **`GC`** — the Global Catalog SPN prefix — to match the screenshot results.

## WHAT I LEARNED
- **DCSync** abuses legitimate DC replication (`DS-Replication-Get-Changes` / `DRSGetNCChanges`) to dump AD hashes; it leaves an **Event ID 4662** record if **DS Access audit policy** is enabled.
- Event 4662 contains only **GUIDs**, so filter for `{1131f6aa-9c07-11d1-f79f-00c04fc2dcd2}` (= DS-Replication-Get-Changes) or the string `Replicating Directory Changes`.
- `rex field=Message "(?P<property>Replicating Directory Changes.*)"` extracts the replication property text into a named field for easy reading.
- **DCShadow** registers a rogue DC to modify AD objects **silently**, requiring Administrator privileges or the KRBTGT hash to create `server`/`nTDSDSA` objects in the Configuration partition.
- DCShadow's footprint: a **new `nTDSDSA` object** and a **Global Catalog SPN appended to a computer object** — the latter is logged in **Event ID 4742**.
- Global Catalog SPNs are formatted as **`GC/hostname...`**, so the `XX` placeholder in the section's regex must be **`GC`**.
- The regex `(?P<gcspn>GC/[a-zA-Z0-9\.\-/]+)` extracts the GC SPN; `search gcspn=*` filters only events where the SPN was found.
- DCShadow detection relies on **anomalous 4742 events** (computer account changes) where a **GC SPN** was newly added — not normal computer-account churn.
- `rex` with named capture groups (`(?P<name>...)`) is a core SPL technique for extracting structured values from `Message` text.
- Auditing must be configured (DS Access for 4662) for these detections to work at all.

