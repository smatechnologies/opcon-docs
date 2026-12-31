---
title: System Health
description: "Use System Health to compare your OpCon security settings with the preferred settings and to see new releases and announcements."
product_area: Administration
audience: System Administrator
version_introduced: "27.0"
tags:
  - Conceptual
  - System Administrator
  - Compliance Team
  - System Configuration
  - Solution Manager
last_updated: 2026-12-30
doc_type: conceptual
---

# System Health

**Theme:** Configure  
**Who Is It For?** System Administrator, Compliance Team

## What Is It?

System Health compares security settings of your OpCon environment with the preferred settings. It also shows new OpCon releases and announcements from Continuous.

System Health only reads and reports. It changes a setting only when you apply a fix and confirm it.

Every check in this release is at the Preferred level. A setting that differs is something for you to review. It is not a failure.

To open System Health, go to **Library** > **System Health**. You need the **View System Health** or **Manage System Health** privilege. For more information, see [Set Up System Health](./system-health-setup.md).

## States

Each result has one of the following states:

| State | Meaning |
| --- | --- |
| Preferred | The setting matches the preferred setting. |
| Differs | The setting is not the preferred setting. |
| Accepted as expected | The setting differs, and someone recorded why this is right for your site. |
| Could not check | OpCon cannot tell. This is the unknown state. The result shows the reason when one is known. |
| Not applicable | The check does not apply. For example, single sign-on is not in use, or an SMTP profile is not set up. |

A disconnected agent keeps its last result for the agent checks. An agent with no earlier result shows as **Not applicable**.

## The Overview Tab

The **Overview** tab shows a count for each state, the time of the last run and the next run, and a list of results. The list first shows the results that differ. Select a count to filter the list.

Select a result to see the following details:

- Why it matters
- How to resolve it
- What was found
- When the result was first seen, last seen, and last changed
- The history of changes, acceptances, and applied fixes

For the list of checks, see [System Health Checks](./system-health-checks.md).

## When the Checks Run

The checks run once a day at the hour set in Server Options. The default is 06:00, server time. The run can start up to an hour after that. If the last completed run is more than 26 hours old, for example after the server was stopped, OpCon also starts a run at another hour.

### Run a Recheck

You need the **Manage System Health** privilege to run a Recheck.

To run the checks now, complete the following steps:

1. Go to **Library** > **System Health**.
2. Select the **Recheck** button.

The page shows **Recheck queued. Results appear within a few minutes.**

A Recheck is limited. By default, you can run one Recheck every 15 minutes. If you try sooner, the page shows **A Recheck ran recently. The next one is allowed at** followed by the time.

Only one run or release feed check happens at a time, including on sites with more than one OpCon API server. If a run is in progress on another server, or a **Check now** is still reading the feed, the page shows **A check is already running on another server. Results will appear when it finishes.** No new run is queued.

A Recheck does not read the release feed. To read the feed now, use **Check now** on the **Releases** tab.

## Resolve a Result

Each check has one of the following kinds of resolution:

| Kind | What you do |
| --- | --- |
| Automatic fix | OpCon changes the setting after you confirm. |
| Guided fix | You enter one value, and OpCon changes the setting after you confirm. |
| Manual steps | You follow the steps on the page. |

The following fixes can be applied by OpCon:

| Check | Button | What changes |
| --- | --- | --- |
| SC-AUTH-002 | **Turn on account lockout (5 attempts)** | **Attempts Before Account Lock** is set to 5. |
| SC-AUTH-003 | **Apply the preferred password policy** | The minimum password length is set to 12. If passwords never expire, the lifetime is set to 365 days. |
| SC-AUTH-004 | **Restrict SSO to my tenant** | The single sign-on Authority is set to your Microsoft Entra tenant. |

To apply a fix, you need both the **Manage System Health** and **Maintain Server Options** privileges.

:::caution

Read the confirmation message before you apply a fix. Account lockout can disable an integration account that uses an old password. A password lifetime can force users to choose a new password at their next sign-in. A wrong tenant stops all single sign-on until the Authority is corrected.

:::

To apply a fix, complete the following steps:

1. Go to **Library** > **System Health**.
2. Select the result that differs.
3. For a guided fix, enter the requested value.
4. Select the button for the fix.
5. Read the confirmation message, and then select the **Apply** button.

The result shows the new state.

## Accept a Setting as Expected

Sometimes a setting that differs is right for your site. You can record that decision. You need the **Manage System Health** privilege.

To accept a setting as expected, complete the following steps:

1. Go to **Library** > **System Health**.
2. Select the result that differs.
3. Select **Accept as expected**.
4. In the **Reason** field, enter at least 20 characters.
5. (Optional) In the **Compensating control** field, enter how you reduce the risk.
6. Select the **Remind me** field and pick a value.
7. Select the **Accept as expected** button.

The result shows as **Accepted as expected**. OpCon keeps who accepted it, when, and why.

### Remind Me

**Remind me** sets a review date. You can pick 3, 6, or 12 months, a custom number of months from 1 to 24, or **Never**. The default is 6 months.

- The acceptance stays in effect through the review date
- From the next day, the result shows as **Differs** again, so that you can review it
- To keep it, accept it again with a new reminder. The earlier reason is filled in for you
- With **Never**, the result stays accepted until the setting changes

An acceptance closes on its own when the setting becomes preferred. To remove an acceptance yourself, select **Revoke** on the result.

## The Releases Tab

The **Releases** tab shows the following:

- Your installed version and, when it is known, its support end date
- Newer OpCon releases, with their release notes and readme
- The latest Windows and UNIX agent releases, and how many of your agents run an older version
- When the release feed was last read, and the result

Release information comes from the release feed or from an uploaded release list. Release notifications are off by default. For more information, see [Set Up System Health](./system-health-setup.md#release-feed).

If you have the **Manage System Health** privilege, you can also:

- Select **Check now** to read the release feed at once. This works at most once a minute, and not while the checks are running. The button shows only when release notifications are on
- Select **Upload release list** to import a list on a server that cannot reach the internet

## The Announcements Tab

The **Announcements** tab shows announcements and CVE statements from Continuous. A CVE statement says whether a published vulnerability affects OpCon.

The list shows items that tell you what to do, such as an upgrade, steps, or a built-in fix. To also find items with nothing to do, such as statements that OpCon is not affected, search by CVE number or word. You can filter by type, impact, and product. Select **Show dismissed and expired** to see older items.

Announcements that need action also appear at the top of the System Health page. Important ones also appear once per sign-in as a message on other pages. **Dismiss** hides an announcement for you only. Other users still see it.

## If the Page Cannot Load

If OpCon cannot read the results, releases, or announcements, the page shows an error message instead of an empty list or a count of zero. Reload the page to try again. If the error stays, check the OpCon API server log.

## Related Topics

- [System Health Checks](./system-health-checks.md)
- [Set Up System Health](./system-health-setup.md)
- [Automation Adoption](./automation-adoption.md)
- [Privileges](./privileges.md)
