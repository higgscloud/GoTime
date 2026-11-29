# GOTime user guide

This guide covers both GOTime extensions from RDCPartner: **GOTime** (free listing, `RDCPartner.gotime-extension`) and **GOTime Pro** (paid listing, `RDCPartner.gotime-pro`). Both have the same pages and the same features. Items marked [[new]] are new in GOTime 2.0 and GOTime Pro 1.3.29 or later.

## Overview

GOTime records the hours you spend on Azure DevOps work items and shows them on a calendar and in reports. It lives inside Azure DevOps; you do not need another tool.

Where to find GOTime:

| Place | What you find there |
|---|---|
| Project menu → **GOTime** → **GOTime Activity** | Your calendar with a heatmap of logged hours |
| Project menu → **GOTime** → **GOTime Report** | Reports with PDF and Excel export |
| Project menu → **GOTime** → **GOTime Guide** | This guide [[new]] |
| Work item form → **Time Logs** tab | Your entries on this work item and the **+ Efor ekle** button |
| Work item toolbar → **⋯** → **Log Time** | Opens the effort dialog for this work item |
| Organization settings → **GOTime Settings** | License, rules, admin users, data export and import |

What is new:

- [[new]] **Activity field** in the effort dialog. The values come from your process, and the chosen activity appears in the Time Logs tab, in reports and in the Excel file.
- [[new]] **Work item sync**: saving an entry increases **Completed Work** and decreases **Remaining Work** on the work item; deleting an entry reverses it.
- [[new]] **+ Efor ekle** button on the Time Logs tab: log time on the open work item without leaving it.
- [[new]] **Calendar**: a **Total** column for each work item and an overtime indicator on days above your daily capacity.
- [[new]] Export files are named `gotime-export-YYYY-MM-DD` (JSON, Excel and PDF).
- [[new]] GOTime 2.0 (free listing): your 1.x data stays as it is, your license status is fetched from the license server, and a one-time welcome window explains this.
- [[new]] This in-product guide in English and Turkish.
- [[new]] **License enforcement** (GOTime 2.0.6, GOTime Pro 1.3.33): every use needs a license from the GOTime license server, including the trial and the Free Tier. When the license expires or the organization has more users than the license allows, GOTime is blocked until a valid license is activated; data is kept and administrators can still export it.

## Installation and licensing

### Install

1. Open the Visual Studio Marketplace page of **GOTime** or **GOTime Pro** and start the installation.
2. Select your Azure DevOps organization and install. You need permission to install extensions in the organization.
3. After installation, the **GOTime** menu appears in every project and **GOTime Settings** appears in Organization settings.

### License and trial

[[new]] GOTime works only with a valid license issued by the GOTime license server. This includes the 30-day trial and the Free Tier: no license is created automatically on installation. Without a valid license, GOTime Activity, GOTime Report, the **Time Logs** tab of work items and the **Log Time** dialog are blocked and time cannot be logged. They show one of these screens with what to do and a **Go to Settings** button that opens GOTime Settings:

- **License required**: the organization has no license yet.
- **License expired**: the expiry date of the license has passed. The license is valid through its expiry date.
- **User limit exceeded**: the organization has more users than the license allows.
- **License invalid**: the license key cannot be verified or was issued for another organization or server host.

Your data is never deleted while GOTime is blocked. Administrators can still open GOTime Settings to activate a new license key and to **Export All Data**, and this guide stays readable. GOTime may also show a short notice that a 30-day trial license can be requested.

![License Required message](images/license-required.png)

An organization administrator activates the license on **Organization settings → GOTime Settings → License Management**:

- **Get 30 Day Demo License** requests a 30-day trial license for your organization from the GOTime license server.
- Or paste a license key into the box and click **Activate License**.

![Activating a license](images/settings-activate-license.png)

When a license is active, the section shows **License Active** together with the organization, user count, expiry date and license version. [[new]] **Users in Organization** shows the number of users counted for the license and when they were counted. Warnings appear here, for example "License expires in 23 days" or a user count above the licensed number. When the license has expired, the user limit is exceeded or the license is invalid, the section shows **License Expired**, **User Limit Exceeded** or **License Invalid** and a box to paste a renewed or upgraded license key. **Remove License** removes the license from the organization.

![License Management with an active license](images/settings-license.png)

Good to know:

- The trial license is issued once per organization.
- When an administrator opens GOTime Settings and the organization has no license or only a trial license, GOTime asks the license server for a license in the background, at most once a day.
- [[new]] **GOTime 2.0 (free listing)**: if your organization already received a license (a trial started in 1.x or a paid license), GOTime fetches it from the license server with the same expiry date. A new trial does not start. **Get 30 Day Demo License** also restores this existing license.
- **GOTime Pro**: if the server answers that a demo license was already issued for the organization, contact support@rdcpartner.com for a license key.
- The **Pricing & Plans** section on the same page lists the plans and the trial terms.
- [[new]] **Users** are the unique members of all teams in all projects of the organization; groups added to a team are not counted. GOTime counts them at most every 6 hours in each browser. If the count fails (for example a network error), the last known count is used; if there is none yet, the user limit is not checked until the next successful count.

### Plans and prices

[[new]] Each plan covers a range of users for one fixed annual price in USD; there is no per-user price. The user count in the license key is the upper limit of the plan. Enterprise+ licenses carry the user count agreed in the contract.

| Plan | Users | Annual price (USD) |
|---|---|---|
| Free Tier | Up to 5 | Free (license on request) |
| Starter | 6–20 | $2 + VAT |
| Professional | 21–50 | $100 + VAT |
| Business | 51–100 | $400 + VAT |
| Enterprise | 101–200 | $1,000 + VAT |
| Enterprise+ | 201+ | $8,000 + VAT |

Prices exclude VAT.

- The 30-day trial includes all features for up to 100 users and is issued once per organization.
- The Free Tier is free for up to 5 users, but it is still a license from the GOTime license server: request it from support@rdcpartner.com.
- Local market pricing: organizations invoiced in Türkiye (registered address and tax number in Türkiye) get local market prices. The **Local market: Türkiye** price list in GOTime Settings and the Turkish version of this guide (**Türkçe**) show them; eligibility is confirmed at purchase.
- To buy, renew or upgrade a license, write to support@rdcpartner.com.

[[new]] After the upgrade to GOTime 2.0, users of organizations that used GOTime 1.x see a welcome window once. It confirms that the data was kept and shows the license type and expiry date. The window appears in English or Turkish depending on the browser language.

![GOTime 2.0 welcome window](images/welcome-2-0.png)

## Logging time

You can log time in three ways. All of them open the same effort dialog.

1. **Calendar**: on **GOTime Activity**, click a cell in a work item row. The dialog opens for that work item and that day.
2. **Time Logs tab** [[new]]: open a work item, go to **Time Logs** and click **+ Efor ekle**. The dialog opens for this work item and today.
3. **Work item toolbar**: open a work item, click **⋯** and choose **Log Time**. The dialog title shows "Log Time - #" and the work item ID.

![Effort dialog](images/effort-dialog.png)

The dialog has these fields:

| Field | Description |
|---|---|
| **Date** | The day of the work. It defaults to today or to the day you clicked on the calendar. |
| **Hours** | Hours worked, in steps of 0.5 (for example 1.5). The default is 1. |
| **Activity** [[new]] | The activity of the work (for example Development or Testing). It is shown only if your process has an Activity field. If the field has values, a choice is required (marked with *). |
| **Note** | Optional, up to 50 characters. |

Below the fields, the dialog shows **Project daily capacity** and **Remaining** hours for the selected day. Click **Save** to record the entry or **Cancel** to close the dialog.

When you save:

- The entry is stored in GOTime and appears on the calendar, on the Time Logs tab and in reports.
- [[new]] **Completed Work** on the work item increases by the hours and **Remaining Work** decreases by the same amount. Remaining Work does not go below 0 and is changed only if it already has a value. Fields that the work item type does not have are skipped.
- [[new]] If the work item has no Activity yet, the activity you chose is written to the work item.

### When you cannot log time

The dialog blocks the entry and shows a message in these cases:

- **The work item is in a blocked state** (for example Closed). The dialog shows "This work item is in "Closed" state. Time entry is blocked in this state." Administrators define these states in GOTime Settings.
- **The work item is assigned to another user.** You can log time on work items assigned to you or on work items with no assignee.
- **The date is in the past** and logging to past dates is not allowed for the project.
- **The hours exceed your remaining daily capacity**: "Limit exceeded. Project daily remaining: …h". Your daily capacity is the sum of your *Capacity per day* values in the current sprint of the project's default team. If you have no capacity in the sprint, every entry is blocked unless an administrator turns on **Allow effort logging without capacity/activity**.
- **Hours** is 0 or less, the note is longer than 50 characters, or no activity is chosen when the Activity list has values.

![A work item in a blocked state](images/effort-dialog-blocked.png)

## Time Logs tab

Every work item form has a **Time Logs** tab. It shows **your own** entries on this work item, from the first day of the month in which the work item was created until today.

![Time Logs tab](images/time-logs-tab.png)

- The header shows the work item ID, your total hours and the **+ Efor ekle** button [[new]].
- The table lists one row per day with the hours of that day. Click a row to see the entries of that day: **Created**, **Hours**, **Activity** [[new]], **Note** and **Action**.
- **Delete** is available only to the admin users set in GOTime Settings. [[new]] Deleting an entry also reverses its effect on Completed Work and Remaining Work.

## Calendar and heatmap

**GOTime Activity** shows your logged hours as a calendar: work items in rows, days in columns.

![GOTime Activity calendar](images/calendar-heatmap.png)

- **Rows**: the work items assigned to you in the current sprint of each project, plus the work items on which you logged time in the period. The **Assigned**, **Logged** and **Both** buttons filter these rows; **Both** is the default.
- **Heatmap**: cells with hours are colored by the amount: up to 2 hours, up to 5 hours and more than 5 hours. Weekends have a separate background.
- [[new]] **Total** column: the hours of each work item in the period.
- **Daily Total** row: the hours of each day. [[new]] If a day is above your daily capacity, the cell turns red and shows the overtime, for example "9h (+1h)".
- Work items in a blocked state are dimmed and cannot be clicked.
- Click a work item title to open the work item. Click a day cell to log time for that day.
- Use **‹** and **›** to move between periods. The calendar does not go beyond today.

### Adding a work item to the calendar

To log time on a work item that is not in the list, click **+ Add Work Item** under the rows, type the work item ID and press Enter (Esc cancels). The work item is added to the calendar and you can click its cells.

![Adding a work item by ID](images/calendar-add-work-item.png)

### Calendar settings

Click **⚙️ Settings** to change the calendar:

- **Period Days**: how many days the calendar shows (1 to 365; the default is 14). Click **Save** to apply.
- **Total Column Position**: **Left** (after the work item name) or **Right** (after the dates).

These settings are stored in your browser and apply only to you.

![Calendar settings](images/calendar-settings.png)

**ℹ️ Show Info** opens a panel with the projects, the current sprints, the number of work items found, the blocked states and the period. **🔍 Hide Info** closes it.

![Data loading info](images/calendar-info.png)

## Reports and export

**GOTime Report** summarizes logged hours by user, project, work item and activity.

![GOTime Report](images/report.png)

1. Set **From Date** and **To Date**. By default, the report covers the current month up to today.
2. Optionally add **Work Item Types** and **Projects** (type to search; **📋 All Projects** adds all projects).
3. **Users**: admin users (set in GOTime Settings) can search and add other users. Other users see only their own hours.
4. Click **Run Report**.

The table shows **User**, **Project**, **Work Item** (ID and title; click to open), **Type**, **Activity** [[new]] and **Hours**. Hours are summed per user, project, work item and activity. The **Summary** panel shows **Total Hours**, the number of **Work Items** and the hours **By User**. The **Selected Items** area lists your current filters; click × on a filter to remove it.

Export the result:

- **📊 Excel** downloads `gotime-export-YYYY-MM-DD.xlsx` [[new]] with two sheets: **Report Data** (User, Project, Work Item ID, Work Item Title, Work Item Type, Activity, Hours) and **Summary** (totals and hours per user).
- **📄 PDF** downloads `gotime-export-YYYY-MM-DD.pdf` with the table and the summary as shown on the page.

## Activity field

[[new]] Azure DevOps processes such as Agile and Scrum have an **Activity** field on tasks (`Microsoft.VSTS.Common.Activity`). GOTime uses it as follows:

- The effort dialog reads the allowed values of the field from the work item type. It also recognizes a custom field named "Activity".
- If the field has values, choosing an activity is required. The empty option is labeled "— seçin —".
- If the work item type has no Activity field, the dialog does not show it and entries are saved without an activity.
- The activity is stored with each entry and appears in the Time Logs tab, in the report table and in the Excel file.
- If the work item has no Activity value yet, GOTime writes the chosen activity to the work item. Azure DevOps sprint capacity is grouped by activity, so this keeps capacity planning and logged time consistent.

To change the list of activities, edit the Activity field of your process in **Organization settings → Process**.

## Settings for administrators

**Organization settings → GOTime Settings** holds the settings of the whole organization. The page is in Organization settings, so Azure DevOps controls who can open it. All sections below the license appear only when a license is active. [[new]] While GOTime is blocked by its license, only **Data Management → Export All Data** stays available.

### Blocked Task States

Enter one work item state per line (case-insensitive), for example Done, Closed and Removed, then click **Save Blocked States**. Nobody can log time on work items in these states, and the calendar dims them.

### Effort Logging Settings

- **Allow effort logging without capacity/activity**: users can log time even without capacity in the active sprint. Sprint limits are removed and work items with logged time appear on the calendar even if they are outside the sprint.
- **Allow logging to past dates**: users can log time on past days. When it is off, only today and future days are allowed.

Click **Save Effort Logging Settings** to apply.

![Blocked states and effort logging settings](images/settings-blocked-effort.png)

### Project Effort Logging Settings

Select a project to override the two settings above for that project. **Use global setting: …** keeps the organization setting; clear it to set a project-specific value. Click **Save Project Settings** to apply or **Clear Selection** to start again.

![Project effort logging settings](images/settings-project.png)

### Admin Users

Search and add users, then click **Save Admin Users**. Admin users can:

- delete time entries on the Time Logs tab,
- select other users in GOTime Report.

![Admin users](images/settings-admin-users.png)

### Data Management

- **Export All Data** downloads all time entries and the global settings as `gotime-export-YYYY-MM-DD.json`. Use it for backups and for moving data to GOTime Pro.
- **Import Data** reads such a JSON file. Entries with the same ID are updated, other entries are added and invalid entries are skipped. From the settings, only the blocked states are imported. At the end, the page shows how many entries were imported and skipped.
- **Delete ALL Time Logs** permanently deletes all time entries of all users and projects. It cannot be undone; export your data first.

![Data management](images/settings-data-management.png)

## Moving from GOTime to GOTime Pro

Your time entries move from the free GOTime to GOTime Pro with the built-in export and import. An organization administrator does this once; users do not need to do anything.

1. **Install GOTime Pro** in your organization. Keep GOTime installed until the move is finished.
2. **Export from GOTime.** Open GOTime Settings of GOTime:
   `https://dev.azure.com/<your-organization>/_settings/RDCPartner.gotime-extension.effort-settings-hub`
   and click **Export All Data**. A JSON file is downloaded.
3. **Activate GOTime Pro.** Open GOTime Settings of GOTime Pro:
   `https://dev.azure.com/<your-organization>/_settings/RDCPartner.gotime-pro.effort-settings-hub`
   and activate a license in **License Management**. The data sections appear only with an active license.
4. **Import into GOTime Pro.** On the same page, click **Import Data** and select the file from step 2.
5. **Set the settings again.** Only the blocked states are imported. Set **Admin Users**, **Effort Logging Settings** and **Project Effort Logging Settings** in GOTime Pro again.
6. **Check** the calendar and the reports in GOTime Pro. Keep the JSON file as a backup.
7. When everything is in place, you can uninstall GOTime in **Organization settings → Extensions**.

Notes:

- Both extensions appear as **GOTime Settings** in Organization settings. Use the addresses above to open the right one.
- Run the import on a new GOTime Pro installation: entries with the same ID are overwritten.
- The import does not change Completed Work or Remaining Work on work items. These fields were already updated when the time was logged.
- [[new]] **Export All Data** stays available to administrators even when the license has expired or the user limit is exceeded. Import and delete need an active license.
- Do not uninstall GOTime before the export: removing an extension can delete its data.

## Frequently asked questions

### I cannot see GOTime Activity or GOTime Report

The pages are in the **GOTime** group of the project menu. If you see **License required**, **License expired**, **User limit exceeded** or **License invalid**, ask an administrator to activate a valid license in GOTime Settings.

### Why can I not save an entry?

Read the message in the dialog. The usual reasons are a blocked work item state, a work item assigned to someone else, a past date, or hours above your remaining daily capacity. See [When you cannot log time](#when-you-cannot-log-time).

### Why do I see "Limit exceeded" although I worked these hours?

GOTime compares your hours with your capacity in the current sprint. Ask your team lead to set your *Capacity per day* in the sprint, or ask an administrator to turn on **Allow effort logging without capacity/activity**.

### Can I see my colleagues' hours?

The calendar and the Time Logs tab always show your own entries. In GOTime Report, admin users can select other users.

### Who can delete entries?

Only the admin users set in GOTime Settings. Deleting an entry also reverses Completed Work and Remaining Work on the work item.

### Where is my data stored?

GOTime stores time entries and settings in the extension data storage of your Azure DevOps organization. The license is checked with the GOTime license server.

### Does GOTime change my work items?

Yes, when you log or delete time: Completed Work, Remaining Work and, if empty, Activity. GOTime does not change other fields.

### Are calendar settings shared with my team?

No. Period Days and Total Column Position are stored in your browser.

### How do I get help?

Write to support@rdcpartner.com.
