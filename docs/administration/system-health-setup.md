---
title: Set Up System Health
description: "Grant the System Health privileges, set the System Health server options, and set up the release feed."
product_area: Administration
audience: System Administrator
version_introduced: "27.0"
tags:
  - Procedural
  - System Administrator
  - System Configuration
  - Solution Manager
last_updated: 2026-12-30
doc_type: procedural
---

# Set Up System Health

**Theme:** Configure  
**Who Is It For?** System Administrator

## What Is It?

Use this page to give users access to System Health and Automation Adoption, and to set the related server options.

## Privileges

| Privilege | ID | What it allows |
| --- | --- | --- |
| View System Health | 501 | See the System Health page and dismiss announcements for yourself. |
| Manage System Health | 502 | Everything in View System Health. Also run a Recheck, accept and revoke, check the release feed, upload a release list, and upload `TaskCount.json`. |
| View Automation Adoption | 503 | See the Automation Adoption page. |

The `ocadm` role has these privileges. No other role gets them automatically. Add them to the roles that need them. For more information, see [Privileges](./privileges.md).

- To apply a fix, a user also needs **Maintain Server Options**
- To change the System Health server options, a user needs **Maintain Server Options**
- To turn on the release feed, change the feed address, or turn off the signature check, a user needs both **Maintain Server Options** and **Manage System Health**
- To upload `TaskCount.json` in Solution Manager, a user needs both **View Automation Adoption** and **Manage System Health**

## Server Options

To change the settings, complete the following steps:

1. Go to **Library** > **Server Options**.
2. Select the **System Health** tab.
3. Change the settings.
4. Save your changes.

| Setting | Default | Description |
| --- | --- | --- |
| **Run the daily System Health checks** | On | When off, the daily run and the daily read of `TaskCount.json` stop. A Recheck still works. The release feed has its own setting. |
| **Hour of the daily run (0-23, server time)** | 6 | When the checks run. The run also reads `TaskCount.json`. |
| **Minimum minutes between Rechecks by one user** | 15 | A number from 1 to 1440. |
| **Folder holding TaskCount.json** | Empty | The `SCTASKCOUNTPATH` setting. See [TaskCount.json Location](./automation-adoption.md#taskcountjson-location). |
| **Release notifications and upgrades** | Off | **Off**: OpCon does not check for new releases. **Notification only**: OpCon shows new releases and announcements. **Download and apply upgrades**: OpCon also lets administrators download and apply Core, agent, and relay upgrades. |
| **Hour of the daily release check (0-23, server time)** | 6 | When OpCon reads the release feed. This is separate from the hour of the daily run. |
| **Release feed address** | Empty | Where OpCon reads the release feed. See [Release Feed](#release-feed). |
| **Require a signed feed index** | On | OpCon reads feed files only if they match the signed index. |

**Download and apply upgrades** turns on remote upgrades for the whole OpCon instance. If you then change the setting to **Off** or **Notification only**, remote upgrades are turned off. For how to run an upgrade, see [Remote Agent Upgrades](../Files/UI/Solution-Manager/Remote-Agent-Upgrades.md) and [Upgrading a relay](../Files/UI/Solution-Manager/Library/Relays/Managing-Relays.md#upgrading-a-relay).

## Release Feed

The release feed supplies the **Releases** and **Announcements** tabs. Release notifications are off by default. When they are on, the OpCon server reads the feed once a day and when you select **Check now**. It sends nothing about your system.

The **Release feed address** setting accepts the following values:

| Value | What OpCon reads |
| --- | --- |
| Empty | The `Security-Center/Feed` folder of the upgrade file location. This is the folder or share set by `UpgradeFilesDirectory`, which is the Continuous upgrade share by default. |
| An absolute folder path on the server | A local copy of the feed folder. Use this for a site with no internet access. |
| An `https://` folder address | A feed folder on a public file share of the same type as the Continuous upgrade share. |
| An `https://` address that ends in `.json` | A signed release list. The signature file must be beside it, with `.p7s` added to the name. |

OpCon never reads the feed over plain `http://`.

:::note

A folder address over `https://` needs a share that lists its files in the same way as the Continuous share. A standard web server may not work. For your own web server, publish the signed release list (`releases.json` and `releases.json.p7s`).

:::

### Publish the Feed to a Local Folder

A server with no internet access can read the feed from a folder. Get the complete feed folder on a computer that has internet access, or ask Continuous Support for a copy. Then complete the following steps:

1. Copy the folder to the OpCon API server, or to a share that the server can read. Keep the file names and the folder layout.
2. Make sure that the service account of the OpCon API server can read the folder.
3. Set **Release feed address** to the absolute path of the folder. You can leave the address empty if you copy the folder to `Security-Center/Feed` in the folder set by `UpgradeFilesDirectory`.
4. Set **Release notifications and upgrades** to **Notification only**.
5. Save your changes.
6. Go to the **Releases** tab of System Health and select **Check now**.

The feed folder has the following layout:

```text
Feed/
  feed-index.json
  feed-index.json.p7s
  Releases/
  Announcements/
```

`feed-index.json` lists the files in `Releases` and `Announcements`. Copy all of these files together, from the same date. To update an offline site, replace the whole folder, and then select **Check now** or wait for the daily release check.

If you cannot copy the folder, you can [upload a release list](#upload-a-release-list) instead.

### Signature Checks

The feed is signed by Continuous. If the signed index is missing or not valid, or a file does not match it, OpCon refuses the whole read. It keeps the releases and announcements it already has, and the **Releases** tab shows the reason. Do not edit the feed files.

Clear **Require a signed feed index** only to test with unsigned files. When it is off, the **Releases** tab shows a warning. A signed release list (`.json`) is always checked.

### Upload a Release List

If you do not want the server to read a feed, you can upload a release list. You need the **Manage System Health** privilege.

To upload a release list, complete the following steps:

1. Go to **Library** > **System Health**.
2. Select the **Releases** tab.
3. Select **Upload release list**.
4. Choose both `releases.json` and its signature file `releases.json.p7s`.
5. Select **Import**.

## Related Topics

- [System Health](./system-health.md)
- [Automation Adoption](./automation-adoption.md)
- [Privileges](./privileges.md)
- [OpCon Server Options](./server-options.md)
