# Creating Custom Splunk Applications

## Description/Explanation

This HTB Academy section, **Creating Custom Splunk Applications**, walks through building a custom Splunk app from scratch to organize detections for a specific monitoring purpose (here, Active Directory attack detection). It covers creating the app via Splunk Web, understanding the app's directory structure under `$SPLUNK_HOME/etc/apps/`, editing the navigation XML (`default.xml`), creating and configuring a Classic Dashboard with a time input and statistical table panel, storing the dashboard under `local/data/ui/views/`, adding it to the navigation bar, restarting Splunk to apply changes, grouping multiple dashboards under a single nav entry with the `<collection>` tag, and finally upgrading/importing the provided `Detection-of-Active-Directory-Attacks.tar.gz.tar` app via **Apps → Manage Apps → Install app from file**.

## Summary

This section covers **custom Splunk app creation, dashboard building, and navigation configuration**:

1. **Create the app via Splunk Web**:
   - Go to **Apps → Manage Apps → Create app**.
   - Fill in:
     - **Name**: e.g., `Academy hackthebox - Detection of Active Directory Attacks`
     - **Folder name**: similar to the app name (corresponds to the directory under `$SPLUNK_HOME/etc/apps/`)
     - **Version**: `1.0.0`
     - **Description**: app description
     - **Template**: `barebones`
   - Click **Save** — the app appears in the **Apps** menu and on the Splunk Web home page.

2. **Explore the app directory structure** (`$SPLUNK_HOME/etc/apps/<app>/`):
   - **`/bin`** — scripts
   - **`/default`** — configuration, views, dashboards, app navigation (shipped defaults)
   - **`/local`** — user-modified versions of config/views/dashboards/navigation
   - **`/metadata`** — permissions files

3. **Navigation file** — `$SPLUNK_HOME/etc/apps/<app>/default/data/ui/nav/default.xml`:
   ```xml
   <nav search_view="search">
     <view name="search" default='true' />
     <view name="analytics_workspace" />
     <view name="datasets" />
     <view name="reports" />
     <view name="alerts" />
     <view name="dashboards" />
   </nav>
   ```
   - Top-level `<nav>` is the parent; `search_view="search"` sets the default search view (inherited from Search & Reporting).
   - Each `<view>` corresponds to an item in the app bar; `default='true'` marks the app home page (here, `search`).
   - The views correspond to views inherited from the Search & Reporting app.

4. **Create your first dashboard**:
   - Go to **Dashboards → Create New Dashboard**.
   - Enter **title** (e.g., `Domain Reconnaissance`), description, permissions, and select **Classic Dashboards**.
   - In the dashboard editor:
     - Add a **Time input** (label `Time`, token `time`, default time range).
     - Add a **Statistics Table panel**: pick the Shared Time Picker time range, set **Content Title** (e.g., `Sysmon Process events`), and enter the **Search String**.
     - Use input tokens in the search by enclosing them in dollar signs: `$user$`.
     - Click **Add to Dashboard** and **Save**.

5. **Dashboard storage**:
   - Saved under `<AppPath>/local/data/ui/views/<dashboard_title>.xml`.
   - To add the dashboard to the navigation bar, append the dashboard title as a `<view>` in `<AppPath>/local/data/ui/nav/default.xml`:
     ```xml
     <view name="domain_reconnaissance" />
     ```

6. **Restart Splunk** — reboot the Splunk instance; the dashboard then appears in the navigation bar.

7. **Group dashboards in navigation**:
   - To group multiple dashboards under one nav entry, use the `<collection>` tag:
     ```xml
     <collection label="Command and Control">
       <view name="c2_investigator" />
       <view name="c2_investigator_zeek" />
     </collection>
     ```

8. **Upgrade the provided custom app**:
   - Download **`Detection-of-Active-Directory-Attacks.tar.gz.tar`** from the module's **Resources** section (top right).
   - Go to **Apps → Manage Apps → Install app from file → Browse** → check **✓ Upgrade app** (overwrites the app if it already exists) → **Upload**.
   - Then explore the custom app to see how it improves monitoring capabilities.

## What I did

- Created a custom Splunk app via **Apps → Manage Apps → Create app** using the `barebones` template, named `Academy hackthebox - Detection of Active Directory Attacks`, version `1.0.0`.
- Explored the app's directory structure under `$SPLUNK_HOME/etc/apps/` — `bin`, `default`, `local`, `metadata`.
- Reviewed the default navigation XML (`default/data/ui/nav/default.xml`) and understood `search_view`, `<view>`, and `default='true'`.
- Created a Classic Dashboard titled `Domain Reconnaissance` via **Dashboards → Create New Dashboard**.
- Configured the dashboard editor:
  - Added a **Time input** (token `time`, label `Time`).
  - Added a **Statistics Table panel** titled `Sysmon Process events` with a search string using the `$time$` token.
- Noted the dashboard is saved at `<AppPath>/local/data/ui/views/<dashboard_title>.xml`.
- Added the dashboard to the navigation bar by appending `<view name="domain_reconnaissance" />` to `local/data/ui/nav/default.xml`.
- Restarted Splunk to apply the changes and verified the dashboard appeared in the nav bar.
- Reviewed `<collection>` grouping for multiple dashboards under a single nav entry (e.g., `Command and Control` with `c2_investigator` and `c2_investigator_zeek`).
- Reviewed how to upgrade the provided app: download `Detection-of-Active-Directory-Attacks.tar.gz.tar` from Resources, then **Apps → Manage Apps → Install app from file → Browse → ✓ Upgrade app → Upload**.

## What I learned

- A Splunk app is a self-contained directory under `$SPLUNK_HOME/etc/apps/` with `bin`, `default`, `local`, and `metadata` subdirectories.
- The `barebones` template gives a minimal app skeleton with the standard Search & Reporting views.
- App navigation is defined in XML (`default/data/ui/nav/default.xml`):
  - `search_view="search"` sets the default search view.
  - `<view name="...">` entries become items in the app bar.
  - `default='true'` selects the app's home page.
- Dashboards created through the UI are stored in `<AppPath>/local/data/ui/views/<dashboard_title>.xml`; to expose them in the nav bar, add a `<view>` entry in `local/data/ui/nav/default.xml`.
- `<collection label="...">` groups multiple dashboards under a single nav entry (e.g., grouping `c2_investigator` and `c2_investigator_zeek` under `Command and Control`).
- Dashboard editor supports **inputs** (Time, etc.) and **panels** (Statistics Table); tokens are referenced in searches with `$token$` (e.g., `$time$`, `$user$`).
- `local/` overrides `default/` for user-modified files — a core Splunk configuration precedence concept.
- Changes to `nav/default.xml` require a **Splunk restart** to appear.
- Upgrading an existing app from a `.tar.gz` file via **Manage Apps → Install app from file** with **✓ Upgrade app** checked overwrites the existing app — useful for deploying prebuilt detection packs like `Detection-of-Active-Directory-Attacks`.
- The module-provided `Detection-of-Active-Directory-Attacks` app can be downloaded from Resources and installed/upgraded into the lab Splunk instance for hands-on exploration.