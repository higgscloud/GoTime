> **GOTime Pro is available:** https://marketplace.visualstudio.com/items?itemName=RDCPartner.gotime-pro
> New customers: please install [GOTime Pro](https://marketplace.visualstudio.com/items?itemName=RDCPartner.gotime-pro). Existing GOTime installations keep working and keep all their data.

# GOTime: Time Tracker for Azure DevOps

Keep projects on track with clear, reliable time visibility—right where your teams work. GOTime records the hours your team spends on Azure DevOps work items and shows them on a calendar heatmap and in reports, without another tool.

## Watch it in action

[![GOTime demo video](https://img.youtube.com/vi/-rHdwaSrKzQ/maxresdefault.jpg)](https://www.youtube.com/watch?v=-rHdwaSrKzQ)

Click to watch a quick demo of GOTime in action.

## Why teams choose GOTime

- **Frictionless logging**: Team members add hours directly on work items in seconds.
- **Instant visibility**: See daily activity and trends on a clean calendar view.
- **Accountability made easy**: Time Logs show who logged what, when, and on which task.
- **Plan with confidence**: Track remaining capacity and avoid over‑allocations.
- **Works with your process**: Respect your existing states and flows; optionally block logging on closed items.

## What you get

- **Calendar (GOTime Activity)**: an at‑a‑glance heatmap of your logged hours with a Total column, a Daily Total row and an overtime indicator on days above your capacity.
- **Effort dialog**: fast entry with date, hours, Activity and an optional note, opened from the calendar, the work item toolbar or the **Time Logs** tab.
- **Work item sync**: saving an entry increases **Completed Work** and decreases **Remaining Work**; deleting an entry reverses it.
- **Activity field**: the activity of each entry comes from your process and appears in the Time Logs tab, in reports and in Excel.
- **Time Logs tab**: your entries on each work item, day by day, with notes.
- **Reports (GOTime Report)**: hours by user, project, work item and activity, with PDF and Excel export.
- **Administrator controls**: blocked states, capacity and past‑date rules (organization‑wide or per project), admin users, data export and import.
- **Built-in user guide**: an illustrated guide in English and Türkçe under **GOTime → GOTime Guide**.

## Built for project managers

- **Clarity**: Understand progress without chasing updates.
- **Predictability**: Spot risks early with visible workload and trends.
- **Simplicity**: No extra systems to maintain; lives inside Azure DevOps.
- **Adoption**: Minimal change for teams—designed to be used every day.

## Seamless in Azure DevOps

- Lives inside work items and project hubs—no context switching.
- Respects your permissions and organization policies.
- Time entries and settings are stored in the extension data storage of your Azure DevOps organization; only the license is checked with the GOTime license server.
- Works with Azure DevOps Services and Azure DevOps Server.

## Pricing

**Installing GOTime from the Marketplace is free.** Using it requires a GOTime license from RDC Partner, which an organization administrator activates in *Organization settings → GOTime Settings → License Management*:

- **30-day free trial**: **Get 30 Day Demo License** issues a trial license with all features for up to 100 users, once per organization.
- **Existing licenses**: if your organization already received a license with GOTime 1.x (a trial or a paid license), GOTime 2.0 fetches it from the license server with the same expiry date; no new trial starts.
- **Free Tier (up to 5 users)**: free, but still a license from the license server; request it from support@rdcpartner.com.
- **Paid plans**: paste the license key you received from RDC Partner and click **Activate License**. To buy a license, write to support@rdcpartner.com.

| Plan | Users | Annual price (USD) |
|---|---|---|
| **Free Tier** | Up to 5 | Free (license on request) |
| **Starter** | 6–20 | $2 + VAT |
| **Professional** | 21–50 | $100 + VAT |
| **Business** | 51–100 | $400 + VAT |
| **Enterprise** | 101–200 | $1,000 + VAT |
| **Enterprise+** | 201+ | $8,000 + VAT |

Prices exclude VAT. Each plan is one fixed annual price for its user range; there is no per-user price. The user count in the license key is the upper limit of the plan; Enterprise+ licenses carry the user count agreed in the contract. **Organizations in Türkiye**: local pricing applies; see the Turkish user guide in the product (**GOTime → GOTime Guide → Türkçe**) or contact support@rdcpartner.com.

> **Local market pricing:** GOTime offers local market prices in selected markets. Local market prices apply to organizations invoiced in that market (registered address and tax number in the market) and are confirmed at purchase. Currently available in **Türkiye**: [local market price list (Türkçe)](https://github.com/higgscloud/GoTime/blob/main/FIYATLAR.md).

**Enforcement.** Every license, including the 30-day trial and the Free Tier, is issued by the GOTime license server; nothing works without one. When the license expires, or when the organization has more users than the license allows (users are the unique members of all teams in the organization), GOTime is blocked: time entry, the **Time Logs** tab, **Log Time**, **GOTime Activity** and **GOTime Report** stop working until a valid license is activated. Your data is never deleted: administrators can still activate a new key and **Export All Data** in GOTime Settings, and the **GOTime Guide** stays readable.

All plans include all features: calendar, time logging on work items, reports, Excel and PDF export, administrator controls, capacity integration, data backup and restore, Azure DevOps Services and Azure DevOps Server support. The same plans are shown in the product under *GOTime Settings → Pricing & Plans* and on the **Pricing** tab of this page. For custom pricing for large organizations, multi‑year discounts or volume licensing, contact support@rdcpartner.com.

## User guide

This section is a short version of the user guide. The full illustrated guide, in **English and Türkçe**, is part of the product: open any project and go to **GOTime → GOTime Guide**.

### Where to find GOTime

| Place | What you find there |
|---|---|
| Project menu → **GOTime** → **GOTime Activity** | Your calendar with a heatmap of logged hours |
| Project menu → **GOTime** → **GOTime Report** | Reports with PDF and Excel export |
| Project menu → **GOTime** → **GOTime Guide** | The full user guide (English / Türkçe) |
| Work item form → **Time Logs** tab | Your entries on this work item and the **+ Efor ekle** button |
| Work item toolbar → **⋯** → **Log Time** | Opens the effort dialog for this work item |
| Organization settings → **GOTime Settings** | License, rules, admin users, data export and import |

### 1. Install and activate a license

1. Install GOTime from this page into your Azure DevOps organization (you need permission to install extensions).
2. The **GOTime** menu appears in every project and **GOTime Settings** appears in Organization settings.
3. An organization administrator opens **Organization settings → GOTime Settings → License Management** and either clicks **Get 30 Day Demo License** or pastes a license key and clicks **Activate License**.

![Activating a license](../guide/images/settings-activate-license.png)

When the license is active, the section shows **License Active** with the organization, user count, expiry date and license version, and warns you before the license expires. Without a valid license (no license, expired, or more users than the license allows), GOTime Activity, GOTime Report, the **Time Logs** tab and the **Log Time** dialog show **License required**, **License expired** or **User limit exceeded** with what to do and a **Go to Settings** button; time cannot be logged. While the license is expired or invalid, License Management also shows a box to paste a renewed or upgraded key.

![License Management with an active license](../guide/images/settings-license.png)

Good to know: the trial license is issued once per organization. **GOTime 2.0**: if your organization already received a license (a trial started in 1.x or a paid license), GOTime fetches it from the license server with the same expiry date, and **Get 30 Day Demo License** restores it; a new trial does not start. Organizations that used GOTime 1.x see a one-time welcome window confirming that their data was kept.

### 2. Log time

You can log time in three ways; all of them open the same effort dialog:

- **Calendar**: on **GOTime Activity**, click a cell in a work item row (that work item, that day).
- **Time Logs tab**: open a work item, go to **Time Logs** and click **+ Efor ekle** (this work item, today).
- **Work item toolbar**: open a work item, click **⋯** and choose **Log Time**.

![Effort dialog](../guide/images/effort-dialog.png)

| Field | Description |
|---|---|
| **Date** | The day of the work. Defaults to today or to the day you clicked on the calendar. |
| **Hours** | Hours worked, in steps of 0.5 (for example 1.5). The default is 1. |
| **Activity** | The activity of the work (for example Development or Testing). Shown only if your process has an Activity field; required when the field has values. |
| **Note** | Optional, up to 50 characters. |

The dialog also shows the **project daily capacity** and the **remaining** hours for the day. When you save, the entry appears on the calendar, on the Time Logs tab and in reports, **Completed Work** on the work item increases and **Remaining Work** decreases by the same hours (Remaining Work never goes below 0). If the work item has no Activity yet, the chosen activity is written to it.

GOTime blocks an entry and tells you why when:

- the work item is in a **blocked state** (for example Closed), defined by your administrator;
- the work item is **assigned to another user** (you can log on your own and on unassigned work items);
- the date is **in the past** and past dates are not allowed for the project;
- the hours exceed your **remaining daily capacity** ("Limit exceeded"). Daily capacity is the sum of your *Capacity per day* values in the current sprint of the project's default team. With no capacity in the sprint, every entry is blocked unless an administrator turns on **Allow effort logging without capacity/activity**.

![A work item in a blocked state](../guide/images/effort-dialog-blocked.png)

### 3. Review your entries on the work item

Every work item form has a **Time Logs** tab with **your own** entries on that work item: one row per day with the hours, and the entries of the selected day (**Created**, **Hours**, **Activity**, **Note**). Only admin users can **Delete** an entry; deleting also reverses its effect on Completed Work and Remaining Work.

![Time Logs tab](../guide/images/time-logs-tab.png)

### 4. Calendar and heatmap

**GOTime Activity** shows your logged hours with work items in rows and days in columns.

![GOTime Activity calendar](../guide/images/calendar-heatmap.png)

- **Rows**: work items assigned to you in the current sprint, plus work items you logged time on in the period. Filter with **Assigned**, **Logged** and **Both** (default).
- **Heatmap**: cells are colored by hours (up to 2, up to 5, more than 5); weekends have their own background.
- **Total** column per work item and **Daily Total** row. A day above your daily capacity turns red and shows the overtime, for example "9h (+1h)".
- Work items in a blocked state are dimmed. Click a title to open the work item, click a cell to log time for that day, use **‹ ›** to move between periods.
- **+ Add Work Item**: type a work item ID to add a work item that is not in the list.
- **⚙️ Settings**: **Period Days** (1 to 365, default 14) and **Total Column Position** (Left or Right), stored in your browser. **ℹ️ Show Info** lists the projects, current sprints, blocked states and period.

### 5. Reports and export

**GOTime Report** sums logged hours by user, project, work item and activity.

![GOTime Report](../guide/images/report.png)

1. Set **From Date** and **To Date** (default: the current month up to today).
2. Optionally add **Work Item Types** and **Projects** (**📋 All Projects** adds all projects).
3. **Users**: admin users can add other users; other users see only their own hours.
4. Click **Run Report**. The table shows **User**, **Project**, **Work Item**, **Type**, **Activity** and **Hours**; the **Summary** panel shows **Total Hours**, **Work Items** and hours **By User**.

**📊 Excel** downloads `gotime-export-YYYY-MM-DD.xlsx` (sheets *Report Data* and *Summary*); **📄 PDF** downloads `gotime-export-YYYY-MM-DD.pdf` with the table and the summary.

### 6. Activity field

Processes such as Agile and Scrum have an **Activity** field on tasks (`Microsoft.VSTS.Common.Activity`); GOTime also recognizes a custom field named "Activity". The effort dialog reads the allowed values from the work item type, the activity is stored with each entry and appears in the Time Logs tab, the report and the Excel file. Azure DevOps sprint capacity is grouped by activity, so filling an empty Activity on the work item keeps capacity planning and logged time consistent. Change the list of activities in **Organization settings → Process**.

### 7. Settings for administrators

**Organization settings → GOTime Settings** holds the settings of the whole organization. The sections below the license appear when a license is active. While GOTime is blocked by its license, only **Data Management → Export All Data** stays available, so your data is never held back.

- **Blocked Task States**: one state per line (case-insensitive), for example Done, Closed, Removed. Nobody can log time on work items in these states.
- **Effort Logging Settings**: **Allow effort logging without capacity/activity** and **Allow logging to past dates**.
- **Project Effort Logging Settings**: override the two settings above for a single project, or keep **Use global setting**.
- **Admin Users**: users who can delete time entries and select other users in GOTime Report.

![Blocked states and effort logging settings](../guide/images/settings-blocked-effort.png)

![Admin users](../guide/images/settings-admin-users.png)

- **Data Management**: **Export All Data** downloads all time entries and the global settings as `gotime-export-YYYY-MM-DD.json` (for backups and moving data); **Import Data** reads such a file (entries with the same ID are updated, others are added; from the settings only the blocked states are imported); **Delete ALL Time Logs** permanently deletes all entries and cannot be undone.

![Data management](../guide/images/settings-data-management.png)

## Moving to GOTime Pro (data migration)

Your time entries and settings move to GOTime Pro with the built-in export and import:

1. **Install GOTime Pro** in your organization: https://marketplace.visualstudio.com/items?itemName=RDCPartner.gotime-pro. Keep GOTime installed until the move is finished.
2. **Export from GOTime.** Open GOTime Settings of GOTime
   (`https://dev.azure.com/<your-organization>/_settings/RDCPartner.gotime-extension.effort-settings-hub`)
   and click **Export All Data**. A JSON file with all time entries and settings is downloaded.
3. **Activate GOTime Pro.** Open GOTime Settings of GOTime Pro
   (`https://dev.azure.com/<your-organization>/_settings/RDCPartner.gotime-pro.effort-settings-hub`)
   and activate a license in **License Management**. The data sections appear only with an active license.
4. **Import into GOTime Pro.** On the same page, click **Import Data** and select the file from step 2.
5. **Set the settings again.** Only the blocked states are imported. Set **Admin Users**, **Effort Logging Settings** and **Project Effort Logging Settings** in GOTime Pro again.
6. **Check** the calendar and the reports in GOTime Pro. Keep the JSON file as a backup.
7. When everything is in place, you can uninstall GOTime (*Organization settings → Extensions*).

Notes:
- Both extensions appear as **GOTime Settings** in Organization settings; use the addresses above to open the right one.
- Run the import on a fresh GOTime Pro installation: entries with the same ID are overwritten.
- The import does not change Completed Work or Remaining Work on work items; these were already updated when the time was logged.
- Export and import are done by an organization administrator. Users do not need to do anything.
- **Export All Data** stays available to administrators even when the license has expired or the user limit is exceeded. Do not uninstall GOTime before the export: removing an extension can delete its data.

## Frequently asked questions

**I cannot see GOTime Activity or GOTime Report.**
The pages are in the **GOTime** group of the project menu. If you see **License required**, **License expired** or **User limit exceeded**, ask an organization administrator to activate a valid license in GOTime Settings. If the menu is missing, refresh the browser and check that the extension is installed and enabled in *Organization settings → Extensions*.

**The license shows "License Invalid", "License Expired" or "User Limit Exceeded".**
Open *GOTime Settings → License Management* and check the organization (or server host), the expiry date, the licensed user count and **Users in Organization**. A license works only in the organization or on the server host it was issued for, until its expiry date and for up to its user count. Paste a renewed or upgraded key in the box shown there. For a new license key, write to support@rdcpartner.com.

**Why can I not save an entry?**
Read the message in the dialog. The usual reasons are a blocked work item state, a work item assigned to someone else, a past date, or hours above your remaining daily capacity.

**Why do I see "Limit exceeded" although I worked these hours?**
GOTime compares your hours with your capacity in the current sprint. Ask your team lead to set your *Capacity per day* in the sprint, or ask an administrator to turn on **Allow effort logging without capacity/activity**.

**Can I see my colleagues' hours?**
The calendar and the Time Logs tab always show your own entries. In GOTime Report, admin users can select other users.

**Who can delete entries?**
Only the admin users set in GOTime Settings. Deleting an entry also reverses Completed Work and Remaining Work on the work item.

**Where is my data stored?**
In the extension data storage of your Azure DevOps organization. The license is checked with the GOTime license server.

**Does GOTime change my work items?**
Yes, when you log or delete time: Completed Work, Remaining Work and, if empty, Activity. GOTime does not change other fields.

**Are calendar settings shared with my team?**
No. Period Days and Total Column Position are stored in your browser.

## Best practices

**For administrators**

1. Configure blocked states before the team starts using GOTime.
2. Set team capacity in Azure DevOps sprints so that capacity checks are accurate.
3. Review the effort logging settings (organization and project) regularly.
4. Use reports to follow adoption and workload.
5. Export your data regularly as a backup.

**For team members**

1. Log time daily, at the end of each day.
2. Choose the right Activity and add a short note.
3. Watch the remaining capacity shown in the effort dialog.
4. Review your calendar regularly to spot gaps.

## Support

- **Email**: support@rdcpartner.com
- **Full user guide**: in the product under **GOTime → GOTime Guide** (English / Türkçe)

---

**Make time tracking a habit teams actually keep—and decisions you can trust.**
