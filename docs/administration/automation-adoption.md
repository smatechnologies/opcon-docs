---
title: Automation Adoption
description: "See the number of tasks OpCon runs per day, based on the TaskCount.json file used for licensing."
product_area: Administration
audience: System Administrator
version_introduced: "27.0"
tags:
  - Procedural
  - System Administrator
  - Business Analyst
  - Reports
  - Solution Manager
last_updated: 2026-12-30
doc_type: procedural
---

# Automation Adoption

**Theme:** Analyze  
**Who Is It For?** System Administrator, Business Analyst

## What Is It?

The Automation Adoption page shows tasks per day from the `TaskCount.json` file. This is the count used for licensing. OpCon only reads the file. It does not change it or count again.

To open the page, go to **Library** > **Automation Adoption**. You need the **View Automation Adoption** privilege.

## Read the Chart

- Choose a range: 30 days, 60 days, 90 days, 1 year, 3 years, or 5 years
- Choose **Daily**, **Weekly**, **Monthly**, or **Quarterly**. For all but daily, each point is the average per counted day
- **Total** shows all tasks. **Excluding all tagged executables** leaves out the tasks of tagged executables
- The line ends on the last fully counted day. The latest TaskCount run day is hidden because it may be counted only in part
- Days with no data are left out of the averages. A period with no data shows as a gap in the line

## Where the Data Comes From

OpCon reads `TaskCount.json` once a day, with the System Health daily run. A Recheck also reads it. Only new or changed days are imported.

The **Import log** shows each import, its source (**Daily read** or **Upload**), the number of days added and changed, and whether the file signature matches.

If the signature does not match, the page shows a warning and shows the counts as read.

If a file comes from a different license than the data already imported, OpCon does not import it. Counts from two installations are never mixed.

## TaskCount.json Location

If **Folder holding TaskCount.json** (`SCTASKCOUNTPATH`) is empty, OpCon looks in TaskCount's own data folder. On Windows, this is usually `C:\ProgramData\OpConxps\TaskCollection`. OpCon also looks in the `TaskCollection` folder of the OpCon installation.

If the file is somewhere else, set **Folder holding TaskCount.json** to that folder. Enter the folder only, not the file name. The path is as the OpCon API server sees it. The service account of the API server needs read access.

To set the folder, go to **Library** > **Server Options** > **System Health**. For more information, see [Set Up System Health](./system-health-setup.md#server-options).

### Containers

In a container deployment, TaskCount writes `TaskCount.json` to `/app/config`. OpCon does not look there by default.

- Set **Folder holding TaskCount.json** to `/app/config`
- Keep `/app/config` on a persistent volume. Files that are only inside a container are lost when the container is replaced
- If the API runs in a different container from TaskCount, mount the same volume in the API container. Read access is enough. If you mount it at another path, set the folder to that path
- If the API container cannot reach the file, upload it instead

## Upload TaskCount.json

Use upload when OpCon cannot read the file. The file can be at most 20 MB. You need the **View Automation Adoption** and **Manage System Health** privileges.

To upload the file, complete the following steps:

1. Go to **Library** > **Automation Adoption**.
2. Select **Upload TaskCount.json**.
3. Choose your `TaskCount.json` file.

The import appears in the **Import log**, and the chart updates.

## Related Topics

- [System Health](./system-health.md)
- [Set Up System Health](./system-health-setup.md)
