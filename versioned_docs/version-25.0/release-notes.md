---
sidebar_label: "Release Notes"
---

# OpCon Release Notes

This page lists changes for each OpCon release, organized by release version. Each entry is prefixed with one of the following indicators:

- :eight_spoked_asterisk: - New feature or enhancement
- :white_check_mark: - Bug fix

Compatibility notes at the start of each version identify companion components that require updating before or alongside that OpCon release.

### OpCon 25.0.8

**NOTE:** Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 25.0
* **ServiceNow Connector** - 21.4 or higher
* **WebServices Connector** - 21.2 or higher
* **Deploy** - 25.2.0 or higher

**2026 December**

---

## INSTALLATION

### WHAT'S NEW

:white_check_mark: **OC-8505: Installer SQL connectivity check works with ODBC Driver 18** Fixed an issue where the OpCon installer failed its SQL Server connectivity check when ODBC Driver 18 was installed.

:white_check_mark: **OC-7650: INI file settings are preserved during upgrades** Fixed an issue where an OpCon upgrade or repair overwrote existing ini files and cleared the database credentials in SMAODBCConfiguration.dat.

:white_check_mark: **OC-7607: Installer SSL validation fixed** Fixed an issue where the OpCon installer failed SQL Server SSL validation when ODBC Driver 18 was installed.

:white_check_mark: **OC-4379: SMAConnectionConfig accepts special characters in passwords** Fixed an issue where the Reporting Service and SMAConnectionConfig could not connect to SQL Server when the SQL password contained special characters.

### WHY THIS MATTERS

These fixes make installation and upgrades more reliable, reducing friction when deploying or updating OpCon.

---

## CORE ENGINE & INFRASTRUCTURE

### WHAT'S NEW

:white_check_mark: **OC-9166: CloudEvents filters reject incomplete OpCon events** CloudEvents filters now refuse incomplete OpCon events on save.

:white_check_mark: **OC-9147: Expr() keeps the trailing backslash in property values** Fixed an issue where the Expr() function dropped the trailing backslash from the evaluated result of a property expression, causing File Transfer jobs with destinations built from such expressions to fail.

:white_check_mark: **OC-9141: Jobs waiting on a deleted job are released** When a daily job is deleted with $JOB:DEL, SAM now re-evaluates the jobs that were waiting on it. Jobs with an After dependency on the deleted job can start. Jobs with a Requires dependency on the deleted job continue to wait. Previously, SAM logged that it was releasing the waiting jobs but did not re-evaluate them.

:white_check_mark: **OC-9127: BIRT reports run when the SQL Server name includes a port** Fixed an issue where BIRT reports failed with an "Unknown server host name" error when the OpCon SQL Server name included a port, such as server,1433.

:white_check_mark: **OC-9118: A faulty CloudEvents filter no longer disables the other filters** Fixed an issue where a CloudEvents filter with no OpCon events (or with a stored definition that could not be read) stopped every CloudEvents filter from firing. While such a filter existed, posted CloudEvents were accepted but never triggered their OpCon events, and listing, adding or editing filters failed with an error. Such a filter no longer affects the other filters, and it can now be deleted. Saving a CloudEvents filter through the API without at least one OpCon event is now rejected with a validation error (400), as Solution Manager already requires. Also fixed: the cleanup of already-processed CloudEvents history that runs when the OpCon API starts could fail with a SQL syntax error and leave those history records in place; it now completes.

:white_check_mark: **OC-9055: Oversized CloudEvents keys and values are rejected** Oversized CloudEvents keys and values are now rejected with a 422 response.

:white_check_mark: **OC-9053: One failed CloudEvents event no longer blocks the remaining events** Fixed an issue where a failure queuing one matched filter's OpCon event stopped that filter's other events and the remaining filters for the event.

:white_check_mark: **OC-9019: Save daily to master no longer copies the MFT run ID** Fixed an issue where saving a daily job to master, copying a job or schedule, or copying a master job copied the OpCon MFT run ID, causing later MFT jobs to restart a previous transfer run instead of starting a new one. The upgrade also removes any MFT run IDs already stored on MFT master jobs.

:white_check_mark: **OC-9011: Schedule builds no longer restart stale MFT runs** Fixed an issue where a schedule build copied the OpCon MFT run ID from the master job to the daily job, causing the MFT job to restart a previous transfer run and complete without transferring files.

:white_check_mark: **OC-8995: CloudEvents without a time attribute trigger their actions** CloudEvents without a time attribute now trigger their actions.

:white_check_mark: **OC-8959: SMARequestRouter keeps running when a request handler fails to start** Fixed an issue where SMARequestRouter stopped with a duplicate key error on PK_OPCONRSP when a request handler failed to start. The failure is now logged and the router continues to process other requests.

:white_check_mark: **OC-8921: SMANetCom and SMANotifyHandler stop promptly** SMANetCom and SMANotifyHandler now stop promptly when SMAServMan stops.

:white_check_mark: **OC-8915: HISTORY requests archive and purge job history** Fixed SMAProcessor HISTORY requests (archive and purge of job history), which always failed with "ExecuteReader requires an open and available Connection". Note: HISTORY jobs that were failing will now run and archive or purge history; review them before upgrading.

:white_check_mark: **OC-8817: OpCon containers stop gracefully** Stopping an OpCon container (docker stop or Kubernetes pod termination) now shuts the OpCon services down gracefully within seconds instead of the container being force-killed. On 23.0.x, a normal stop is no longer logged as a crash. A new optional SHUTDOWN_TIMEOUT environment variable limits how long the stop waits.

:white_check_mark: **OC-8802: LSAM connections are no longer dropped at SMANetCom startup** Fixed an issue where a logging error during SMANetCom startup could permanently stop communication with one or more agents until SMANetCom was restarted.

:white_check_mark: **OC-8758: Schedule builds no longer spike CPU usage** Fixed an issue where CPU usage spiked during schedule builds because a new SMASchedMan process was started for every build request. Build requests are now processed by a pool of reusable SMASchedMan workers.

:white_check_mark: **OC-8749: LDAP synchronization handles unreadable entries** Fixed an issue where a single unreadable directory entry stopped the entire SMALDAPMon synchronization without details. Unreadable entries are now logged and skipped.

:white_check_mark: **OC-8636: MFT jobs no longer restart stale transfer runs** Fixed an issue where an OpCon MFT job could restart a stale transfer run copied from its master job and complete successfully without transferring any files. The MFT run ID is no longer copied between master and daily jobs during schedule builds, Save Daily to Master, or job and schedule copies.

:white_check_mark: **OC-8617: Job IDs in REST API requests are protected against SQL injection** Fixed a security issue where the job name in a daily job id sent to the REST API (dailyGraphEdges jobIds, dailyJobs ids, and the threshold/resource dependency routes) was placed directly into SQL. Job ids are now bound as query parameters; a request whose job name contains an apostrophe returns an empty result or 404 instead of an error.

:white_check_mark: **OC-8610: Notifications keep processing when job names are long** Fixed an issue where SMANotifyHandler stopped processing all notifications when an internal schedule build, check or delete event produced a job name longer than 150 characters. Such names are now shortened to fit, and a notification that still cannot be written is set aside and logged instead of being retried on every poll.

:white_check_mark: **OC-8427: Schedules with Offset Interval jobs build successfully** Fixed an issue where Offset Interval jobs caused schedule builds to fail.

:white_check_mark: **OC-8368: TX2 messages are no longer orphaned under the Default group** Fixed an issue where TX2 rows were orphaned under <Default> because of how SAM and NetCom stamped them.

:white_check_mark: **OC-8361: SSO settings are protected against SQL injection** Fixed a vulnerability by parameterizing the SSO settings save query (SsoDeleteAndInsertQuery).

:white_check_mark: **OC-8195: Out-of-range log file requests are rejected efficiently** Fixed an issue where GET /api/logs/{filePath} allocated the whole requested range before rejecting a 'to' value beyond the end of the file.

:white_check_mark: **OC-8194: Vision statistics no longer block the scheduler** Fixed an issue where the Vision master-statistics query could block the scheduler.

:white_check_mark: **OC-8178: SAM no longer waits indefinitely on undispatched schedule builds** Fixed an issue where SAM waited indefinitely on a schedule build request that SMARequestRouter never dispatched.

:white_check_mark: **OC-8161: Schedule and job actions are no longer lost when SAM stops** Schedule actions (Hold, Release, Start, Close) and job Add/Delete requests from the REST API or Solution Manager could be silently lost if SAM stopped before applying them. SAM now keeps each request on record until the action is applied and recovers any request still in flight on restart.

:white_check_mark: **OC-8154: The REST API service restarts promptly** Fixed an issue where the SMAOpConRestApi service could hang for an extended period during shutdown when it was restarted.

:white_check_mark: **OC-8143: REST API memory usage stays stable** Fixed an issue where the REST API memory usage grew to several gigabytes when processing large request or response bodies.

:white_check_mark: **OC-8088: Renaming a batch user no longer clears file transfer jobs** Fixed an issue where renaming a batch user cleared the user on file transfer jobs of another platform.

:white_check_mark: **OC-8073: See an accurate description for the SAPQueryProcessor log** Fixed an issue where the Log File Details page in Solution Manager showed the file name instead of a description for the SAPQueryProcessor log.

:white_check_mark: **OC-8072: Add new machines to machine notification groups** Added a fix that unblocks notification group saves after a machine is deleted.

:white_check_mark: **OC-8053: Schedule builds recover from brief database interruptions** Fixed an issue where a database connection interruption at the end of a schedule build could make the build fail or block the schedule from being rebuilt for up to 10 minutes. SchedMan now retries releasing its build lock instead of failing on the first interruption.

:white_check_mark: **OC-8028: View job output from Job History for multi-instance jobs** Fixed an issue where Job Output could not be opened from the Job History view for multi-instance jobs.

:white_check_mark: **OC-8021: SMAFT job type is validated by the REST API** Fixed an issue where the REST API accepted File Transfer master jobs without file transfer details. Such jobs are now rejected, and existing incomplete jobs no longer cause read requests to fail.

:white_check_mark: **OC-8019: SMANetCom reconnects after a SQL connection interruption** Fixed an issue where SMANetCom stopped sending job start messages to agents after a brief interruption of its SQL Server connection, leaving jobs in Start Attempted until the service was restarted. SMANetCom now detects the closed connection and reconnects automatically.

:white_check_mark: **OC-8013: Report exports are better protected** Added validation to the reporting export path and guarded against unknown report types.

:white_check_mark: **OC-7968: Incomplete schedule builds are no longer reported as successful** Fixed an issue where SMASchedMan reported a schedule build as successful when the build was cut short by a transient SQL connection reset.

:white_check_mark: **OC-7918: Reporting filters are validated and use the SAM time zone** Added validation of reporting filter comparers and fixed date filters to resolve in the SAM time zone.

:white_check_mark: **OC-7832: Resources with an All dependency no longer stay Locked** Fixed an issue where a resource could remain stuck in a Locked state after a job with a USEALL resource dependency completed.

:white_check_mark: **OC-7710: REST API memory usage stays stable** Fixed a memory leak in the recyclable memory stream manager.

:white_check_mark: **OC-7677: Filter reports on column names that contain spaces** Fixed an issue where the REST API returned an error when filtering reports on columns whose names contain spaces.

:white_check_mark: **OC-7547: API SAM time zone logging reduced** Fixed an issue where the SAM time zone was logged repeatedly on steady-state polls. The repeated log entry is now suppressed.

:white_check_mark: **OC-7529: Admin role privilege fields are populated** Fixed an issue where the admin role returned empty machine and machine-group privileges.

:white_check_mark: **OC-7469: Admin role returns all accessible schedules** Fixed an issue where the admin role returned fewer accessibleScheduleIds than roles that inherit all access.

:white_check_mark: **OC-7447: Schedule builds recover after a database connection loss** Fixed an issue where schedule builds failed after a transient loss of the database connection because SMARequestRouter stopped processing requests until it was restarted.

:white_check_mark: **OC-7367: Schedule builds detect container reference cycles** Added cycle detection for container-to-sub-schedule references during schedule BUILD.

:white_check_mark: **OC-7359: The Notification Handler recovers from database lock contention** Improved Notification Handler resilience when the OpCon database experiences temporary lock contention. The Notification Handler now recovers automatically from short-lived database blocking instead of being terminated by Servman after extended waits. When a lock wait times out, the Notification Handler also logs the session that held the lock. This diagnostic requires the VIEW SERVER STATE permission, which the OpCon database logins receive from the installer; if it has been revoked, the diagnostic is skipped with a log message and notification processing is not affected.

:white_check_mark: **OC-7321: TLS connections work with an empty client certificate serial number** Fixed an issue where JORS requests and agent connections over TLS could fail with a "Client Certificate with Serial Number not found in repository" error when the TLS client certificate serial number was set to an empty value. An empty value is now treated the same as no client certificate.

:white_check_mark: **OC-7245: See the correct description for the SMANetComTrace log** Fixed an issue where the Log File Details page in Solution Manager showed the SMANetCom log description for the SMANetComTrace log.

:white_check_mark: **OC-6184: LSAM connections are no longer lost at SMANetCom startup** Fixed an issue where LSAM machine connections could be permanently lost at SMANetCom startup when multiple machines connected simultaneously, requiring a service restart to recover. (Collection was modified; enumeration operation may not execute).

:white_check_mark: **OC-5133: SAM pulse continues when daylight saving time ends** Fixed an issue where SAM stopped updating its pulse for about an hour when daylight saving time ended, which caused false OpCon down alerts in cloud monitoring. SAM interval timers, including the pulse and audit archival, now run on UTC so the clock change no longer stalls them.

:white_check_mark: **OC-2704: Instance property values are trimmed of whitespace** Fixed an issue where instance property values entered on a master job were not trimmed of leading and trailing whitespace, causing property lookups on the daily job to fail.

:white_check_mark: **OC-51: z/OS JORS routing uses gateway machine details** Fixed z/OS PSAM JORS routing to use gateway machine connection details.

### WHY THIS MATTERS

These fixes make schedule builds, agent communication, notifications, MFT transfers, CloudEvents and the OpCon API more reliable and secure, so your automation keeps running without manual restarts or unexpected failures.

---

## SOLUTION MANAGER

### WHAT'S NEW

:eight_spoked_asterisk: **OC-8367: Improved login failure message when an account is disabled** Solution Manager now shows a specific message when a login fails because the user's account is disabled. The user detail screen and user list now show an Enabled or Disabled status.

:white_check_mark: **OC-8991: Generated passwords are copied only when you choose** Generated passwords are now copied to the clipboard only when you choose Yes.

:white_check_mark: **OC-8930: Failed schedule deletes are reported correctly** Studio no longer reports a failed schedule delete as successful.

:white_check_mark: **OC-8902: Deleting a master schedule completes reliably** Fixed an issue where deleting a master schedule could hang and fail with a timeout. The delete now completes in a single transaction.

:white_check_mark: **OC-8827: SAM keeps its UTC offset correct after daylight saving changes** SAM now updates its stored UTC offset after daylight saving time changes.

:white_check_mark: **OC-8725: Calendar dates display in order and Cleanup uses your selection** Fixed an issue where calendar dates were not displayed in chronological order and Calendar Cleanup did not act on the chosen option.

:white_check_mark: **OC-8410: Open the Columns panel on the Agents page** Fixed an issue where the columns panel on the Agents page would not open.

:white_check_mark: **OC-8405: The Manage Groups Save button reflects actual changes** Fixed an issue in Solution Manager under Library > Notification Triggers > Manage Groups where the Save button was enabled as soon as you selected a notification group. It now stays disabled until you change something.

:white_check_mark: **OC-8380: View the Schedule and Job History report with the Maintain Job History privilege** Fixed an issue where users with the Maintain Job History privilege could not view the Schedule and Job History report.

:white_check_mark: **OC-8189: Save notification groups that contain deleted schedules or jobs** Fixed an issue where Schedule and Job notification groups containing a deleted schedule or job could not be saved.

:white_check_mark: **OC-8184: Machine notification groups keep their own settings** Switching between Machine notification groups in Solution Manager could show the previous group's selection, and saving would write it to the new group. Each group now shows and saves only its own settings, including the Included/Excluded option.

:white_check_mark: **OC-8123: View execution history for multi-instance jobs** Fixed an error that would occur when viewing a multi-instance job's execution history.

:white_check_mark: **OC-8102: Schedule builds process without an instance restart** Fixed an issue where SMARequestRouter did not re-dispatch a re-submitted SKDBLD request.

:white_check_mark: **OC-8070: Solution Manager no longer sends user data to Gainsight** Removed Gainsight tracking from Solution Manager so that no user activity data is sent to the third-party analytics service.

:white_check_mark: **OC-8008: Filter the Job Executions History page reliably** Fixed a filtering issue and other minor defects on the Job Executions History page.

:white_check_mark: **OC-8002: New Vision cards no longer default to every role** Fixed error with new Vision card defaulting to every role.

:white_check_mark: **OC-7978: Filter and sort the Processes and Agents grids accurately** Fixed case-sensitive filters and non-deterministic sorting in the Processes and Agents grids.

:white_check_mark: **OC-7908: Job Execution History loads without timing out** Fixed an issue with the Job Execution History page timing out from unbounded requests.

:white_check_mark: **OC-7907: Quick filters persist in the Processes view** Fixed an issue where column filters were dropped from the Processes URL in Solution Manager, and sorting was offered on columns that do not support server-side sorting.

:white_check_mark: **OC-7877: Select roles in Self Service button settings** Fixed an issue where roles did not appear in Self Service Button settings.

:white_check_mark: **OC-7766: Number of Runs defaults correctly when enabling Restart Offset** Fixed Number of Runs defaulting to "false" on Restart Offset.

:white_check_mark: **OC-7765: Copy script versions without a false unsaved-changes prompt** Fixed a false unsaved-changes prompt on Copy Version for scripts with CRLF line endings.

:white_check_mark: **OC-7751: Users stay assigned to escalation groups after a rename** Fixed an issue where a user was unassigned from an escalation group after the user was renamed.

:white_check_mark: **OC-7746: Select notification triggers after a user is renamed** Fixed an issue where selecting a notification trigger caused an error after a user was renamed, by resetting the notification trigger event credentials on user rename.

:white_check_mark: **OC-7724: Container jobs complete when all sub-schedule jobs fail** Fixed an issue where a container sub-schedule did not close when all of its jobs failed.

:white_check_mark: **OC-7708: Deleting a user no longer leaves stale event credentials** Fixed an issue where a "Not Found" error when deleting a user could leave stale event credentials.

:white_check_mark: **OC-7655: Sub-schedule jobs run with their dependencies in place** Fixed an issue where a schedule could start before its build was complete, causing jobs to run before their dependencies were created.

:white_check_mark: **OC-7608: Job Execution History date pickers follow your date format** Fixed an issue with Job Execution History date pickers ignoring the user's date format preference.

:white_check_mark: **OC-7603: Run In Command Shell setting is preserved in Studio** Fixed an issue where a Windows job's "Run In Command Shell" setting was silently reset to off when clicking a job node in Studio.

:white_check_mark: **OC-7594: Receive an error when tag fields contain special characters** Fixed an issue with tag fields containing special characters showing as saved without an error.

:white_check_mark: **OC-7561: Set multi-instance schedule properties in French** Fixed the "Add Property Set" button disappearing in the French locale.

:white_check_mark: **OC-7479: Schedules with a null sub-schedule reference load in Solution Manager** Fixed an issue with Solution Manager erroring on schedules with a null sub-schedule reference.

:white_check_mark: **OC-7410: SSO badge populates for all users** Fixed an issue with the SSO badge not populating for some users.

:white_check_mark: **OC-7397: Studio Canvas edges stay visible when scrolling** Fixed an issue with edges disappearing from Studio Canvas when scrolling after a dependency change.

:white_check_mark: **OC-7380: Edit Locked button is available after renaming a job** Fixed issue with the editing unlocked button being unavailable after renaming a job.

:white_check_mark: **OC-7372: Schedule deletion is unaffected by regional settings** Fixed an issue with schedule deletion being affected by regional settings.

:white_check_mark: **OC-7352: Clear the date and schedule selection in Processes** Fixed an issue where the "X" (clear selection) button on the date/schedule count tag did not clear the selection.

:white_check_mark: **OC-7085: Multi-instance sub-schedule dependencies resolve per instance** Fixed an issue where, when a multi-instance schedule ran a sub-schedule through a container job, a job's dependency on a sub-schedule job pointed every instance at the first instance's sub-schedule. Each instance's dependencies now resolve to its own sub-schedule occurrence.

:white_check_mark: **OC-6450: View Script Library cross-references without a SQL error** Fixed a SQL error that could occur when viewing Script Library RPA cross-references.

:white_check_mark: **OC-5352: Threshold cross references show the correct schedule names** Fixed an issue where threshold cross-references showed the wrong schedule name.

:white_check_mark: **OC-4619: Create new schedules** Fixed an issue where new schedules could not be created.

:white_check_mark: **OC-4543: ACS data migration actions handle empty values** Fixed a problem that prevented certain data migration actions in the ACS framework.

:white_check_mark: **OC-2839: Advanced frequency dates apply at build time** Fixed an issue with applying advanced frequency include/exclude dates at build time.

:white_check_mark: **OC-2806: Job context menu shows current information** Fixed an issue where the job context menu in the PERT view showed outdated job information until the page was reloaded.

:white_check_mark: **OC-2504: Self Service button text color corrected** Fixed an issue where Self Service button text was displayed in light blue instead of the configured text color.

:white_check_mark: **OC-160: Only one index defragmentation job runs** Fixed an issue where the SMAUtility install script created a duplicate index defragmentation job. The legacy SMA DBCC Index Defrag job is now disabled.

:white_check_mark: **OC-55: ACS job definitions handle uninstalled integrations** Fixed ACS job definition page handling when an integration is uninstalled.

### WHY THIS MATTERS

These changes make day-to-day work in Solution Manager smoother and more reliable, with more accurate grids, filters, reports and notification groups, clearer login and user status, and dependable Studio and job history views.

---

## OpCon 25.0.7

> **NOTE:** Verify/Upgrade these components if applicable:
> - Enterprise Manager - 25.0
> - ServiceNow Connector - 21.4 or higher
> - WebServices Connector - 21.2 or higher
> - Deploy - 25.2.0 or higher

**2026 June**

## Platform Reliability & Security (Server)

### What's New

✅ **OC-47: Cloud Events API Error Handling Corrected** Resolved an issue where posting to the Cloud Events API with an unprocessable entity incorrectly returned a 500 Internal Server Error instead of a 422.

✅ **OC-2606: ServiceNow Connector Internal Server Error Resolved** Fixed an issue where the ServiceNow Connector POST to `443/api/jobinstanceactions` was returning a 500 Internal Server Error.

✅ **OC-6266: Deprecated SQL Stored Procedure Replaced** Resolved an issue where `SMA_REMAPSQLUSERSTOLOGINS.sql` used a deprecated stored procedure, causing errors during execution.

✅ **OC-6788: SAP DataReader Handling Corrected** Fixed an issue in the SAP `SAPQueryProcessor` where an open DataReader was not closed before a subsequent operation, causing failures.

✅ **OC-6854: AutoMapper Security Vulnerability Addressed** Updated AutoMapper to resolve a known security vulnerability.

✅ **OC-7125: ag-grid CVE-2024-38996 Remediated** Resolved CVE-2024-38996 in `ag-grid-community@24.1.0`.

✅ **OC-7127: ag-grid CVE-2024-39001 Remediated** Resolved CVE-2024-39001 in `ag-grid-community@24.1.0`.

✅ **OC-7171: OpCon API Memory Leak Resolved** Fixed a memory leak in the OpCon API that continued to occur in 25.0.5.

✅ **OC-7249: ACS JSON Escape Sequence Error Fixed** Resolved an issue where SAM inserted path information into JSON when resolving ACS properties, producing an invalid JSON escape sequence.

### Why This Matters
These updates harden the platform against known security vulnerabilities, improve API error accuracy, and resolve backend failures affecting SAP, ServiceNow, and ACS integrations.

---

## Solution Manager Improvements

### What's New

✅ **OC-7: Named Instance Stability Improved** Fixed an issue in Schedule Build where deleting an additional property of a named instance incorrectly removed the entire instance.

✅ **OC-2787: SAP Daily Job Request Details Corrected** Resolved an issue where modifying a daily SAP job caused `skdname` and `jobname` to be missing from the request details.

✅ **OC-4677: ACS Job Editing Streamlined** Fixed an issue where users were unable to save edits to ACS jobs, which required unnecessary extra steps to complete.

✅ **OC-5424: Self Service REGEX Validation Fixed** Resolved an issue preventing users from saving a Self Service button when the user input field contained a valid REGEX statement.

✅ **OC-5760: Schedule Instance Property Resolution Corrected** Fixed an issue where two schedules sharing the same name on the same date caused SI properties to resolve from the first schedule instead of the correct one.

✅ **OC-5864: MFT Authentication Failure Resolved** Fixed an issue where MFT was unable to authenticate, preventing job processing.

✅ **OC-5913: Notification Group Autocomplete Restored** Resolved an issue where Notification Groups in Notification Triggers did not autocomplete.

✅ **OC-6037: ACS Batch User Password Update Fixed** Resolved an issue preventing users from updating an ACS Batch User password.

✅ **OC-6050: ImpEx Schedule Export Restored** Fixed an issue where ImpEx was unable to export a schedule in 26.0.1.

✅ **OC-6067: ACS SDK Duplicate Batch User Names Supported** Resolved an issue in the ACS SDK where it was impossible to add two batch users with the same name for two different integrations.

✅ **OC-6096: Master Jobs Refactored** Refactored master jobs to improve performance and long-term maintainability.

✅ **OC-6103: Vision Remote Instance Connection Restored** Fixed an issue where Vision failed to establish a Remote Instance Connection.

✅ **OC-6113: Studio Auto-Positioning Stability Improved** Resolved an issue in Studio where auto-positioning became chaotic when multiple dependency types were present on the canvas.

✅ **OC-6119: Job Details Load Performance Improved** Resolved a performance issue causing slowness when loading Job Details.

✅ **OC-6124: Studio Threshold/Resource Update Cancellation Fixed** Fixed an issue where users were unable to cancel a Threshold/Resource Update when triggered from the Job Details sidebar in Studio.

✅ **OC-6125: Operations View Column Layout Persistence Restored** Fixed an issue where column layout changes in the Operations view were lost when navigating away.

✅ **OC-6283: SNMP Trap Notification Testing Restored** Resolved an issue preventing users from testing SNMP Trap notifications.

✅ **OC-6727: Audit History Timestamp Accuracy Corrected** Fixed an issue where Audit History displayed incorrect timestamps for OpCon Cloud clients.

✅ **OC-6795: Daily Job Editing with Certain Batch Users Restored** Resolved an issue in OpCon 26 where daily jobs built with certain batch users could not be edited.

✅ **OC-6845: Machine Group Deletion from Schedule Fixed** Fixed an issue where deleting a machine group from a schedule did not complete correctly.

✅ **OC-6911: Instance Name Deletion from Master Schedule Fixed** Resolved an issue where deleting an instance name from a master schedule did not complete correctly.

✅ **OC-6916: Job Output Parsing Formatting Preserved** Fixed an issue where adding additional lines to Job Output Parsing in OpCon 25 broke the formatting.

✅ **OC-6986: Audit History Date & Time Filter Fixed** Resolved a filtering issue on the Date & Time column in the Audit History Report.

✅ **OC-7172: Job History Locale Date Format Corrected** Fixed an issue where Job History date pickers ignored the French locale, displaying MM/DD/YYYY instead of DD/MM/YYYY.

✅ **OC-7188: Script Editor Tab Key Behavior Fixed** Resolved an issue in the Script Editor where pressing the Tab key removed focus from the editor.

✅ **OC-7211: SQL Job 500 Error in Operations Resolved** Fixed an issue where SQL-type jobs threw a 500 error in Operations after passing the Started status.

✅ **OC-7227: Profile Filter Character Limit Issue Fixed** Resolved an issue where creating a new filter on a profile failed due to the 255-character limit being exceeded.

✅ **OC-7273: Self Service Date Variable Format Display Fixed** Fixed an issue where the Date variable in Self Service did not display in the user-selected format.

✅ **OC-7275: Self Service Display Issue Resolved** Fixed a Self Service display issue caused by missing HTML in the rendered output.

✅ **OC-7280: Job History Notes Date Format Corrected** Resolved an issue where job history notes displayed dates in an incorrect format.

✅ **OC-7304: Schedule Build Queue Error After Rename Fixed** Fixed an issue where renaming a schedule caused a schedule build queue error.

✅ **OC-7326: Schedule and Job History Duration in Seconds Restored** Resolved an issue where the Schedule and Job History report did not display duration in seconds.

✅ **OC-7331: PERT View on Multi-Level Schedules Restored** Fixed an issue in OpCon 26.0.4 where users were unable to use the PERT view on multi-level schedules.

✅ **OC-7366: Corrected Date Resolution on DST Change Dates** Fixed an issue where daylight saving time (DST) change dates were resolved to the previous day.

### Why This Matters
These updates improve day-to-day operational stability across scheduling, job configuration, reporting, and the Studio canvas — reducing friction for operators and administrators while resolving a broad set of edge cases surfaced by customers.

## OpCon 25.0.6

**NOTE**: Verify/Upgrade these components if applicable:
* **Enterprise Manager** - 25.0
* **ServiceNow** Connector - 21.4 or higher
* **WebServices** Connector - 21.2 or higher
* **Deploy** - 25.2.0 or higher

**2026 March**

#### Server

:eight_spoked_asterisk: **OC-6304**: Addressed a potential CRLF injection security vulnerability related to MimeKit 4.15.0.

:white_check_mark: **OC-4988**: Fixed an issue in the Notify Handler that could cause logging to stop and delay notification delivery.

:white_check_mark: **OC-5055**: Truncated SQL query in SAM and Critical logs to avoid overflow.

:white_check_mark: **OC-6388**: Fixed an issue where SMAFT jobs intermittently failed to start with a "Missing Machine IP address" error, requiring a Relay or pod restart to recover.

#### Solution Manager

:white_check_mark: **OC-2700**: Fixed an issue where a job using "on occurrence last Friday of the quarter" frequency was excluded even though it was included in the forecast.

:white_check_mark: **OC-2784**: Added a pop-up message when querying SAP would take more than 30 seconds.

:white_check_mark: **OC-3021**: Fixed an issue in Studio where some of the menu items on the right-hand panel were not displayed when a job was selected.

:white_check_mark: **OC-3777**: Fixed an issue in the Tags page where the state of the parent checkbox was not correct.

:white_check_mark: **OC-4140**: Fixed an issue where jobs disappeared in Studio but were visible in the mini-map.

:white_check_mark: **OC-4206**: Fixed an issue where the estimated start time was incorrect when the job depended on another job from the previous day.

:white_check_mark: **OC-4265**: Fixed an issue where users without an email did not get escalation acknowledgements.

:white_check_mark: **OC-4355**: Fixed an issue where viewing cross references for certain resources was giving an error.

:white_check_mark: **OC-4365**: Fixed the lag between selecting a new job and using the buttons, where during that lag the buttons still retrieve the previously selected job.

:white_check_mark: **OC-4366**: Fixed some display issues related to sub-schedule in Studio Canvas.

:white_check_mark: **OC-4452**: Fixed an issue in Master Jobs where removing the primary machine would display a blank page.

:white_check_mark: **OC-4540**: Fixed an issue where schedule level frequency change was ignored at the job level.

:white_check_mark: **OC-4541**: Fixed a validation error in Studio when clicking and dragging lines to create dependencies.

:white_check_mark: **OC-4578**: Fixed a typo in the MCP Master Job “START” Job Summary header so it correctly displays “Job Summary Information.”

:white_check_mark: **OC-4593**: Addressed a Logs endpoint path traversal vulnerability.

:white_check_mark: **OC-4605**: Fixed an issue where jobs with "On Interval" frequencies using interval days could not build.

:white_check_mark: **OC-4639**: Fixed an issue where "Requires XML Escape Sequences" property was not set for ACS agents.

:white_check_mark: **OC-4673**: Fixed issue where the getfrequency by name query wildcards caused problems in Solution Manager.

:white_check_mark: **OC-4756**: Fixed an issue where positive and negative numeric values were not recognized as valid MCP arguments.

:white_check_mark: **OC-4994**: Fixed an issue where changing the selected column in the filter dialog on the Report Details pages caused an error.

:white_check_mark: **OC-5063**: Resolved issue where an SSO user is able to reset their password and log back in as a normal user.  We now have a check in place to confirm that credentials entered during the password recovery workflow are not tied to an SSO user account.

:white_check_mark: **OC-5300**: Fixed an issue where a user without machine privileges was not able to view SMAFT daily jobs.

:white_check_mark: **OC-5422**: Fixed issue with property value containing the ampersand in Notification Manager.

:white_check_mark: **OC-5466**: Fixed an issue preventing users from viewing all job histories when multiple histories exist for a daily job.

:white_check_mark: **OC-5559**: Fixed an issue in Schedule and Job History Report where filtering on "Is Archived = any" did not work.

:white_check_mark: **OC-5861**: Fixed an issue that prevented script versions from being deleted.

:white_check_mark: **OC-5959**: Fixed an issue where RPA Scripts failed to deploy.

:white_check_mark: **OC-5988**: Fixed an issue where deleting a user could prevent jobs with associated events from loading.

:white_check_mark: **OC-6128**: Fixed an issue where the label "Requires All" in Resource Dependency section was truncated.

:white_check_mark: **OC-6204**: Fixed an issue that caused the error "Unable to load the Trigger" when editing a master job.

### REST API

:white_check_mark: **OC-6104**: Added support for a MaxPoolSize configuration key in the API, allowing administrators to specify the maximum connection pool size via SMAODBCConfig.DAT.

## OpCon 25.0.5

**NOTE**: Verify/Upgrade these components if applicable:
* **Enterprise Manager** - 25.0
* **ServiceNow** Connector - 21.4 or higher
* **WebServices** Connector - 21.2 or higher
* **Deploy** - 25.2.0 or higher

**2026 February**

## Installation Improvements

### What's New

:white_check_mark: **OC-3457: Database Role Updates More Reliable**
Resolved an issue where new tables were not properly added to the opconxps role when upgrading certain databases.

### Why This Matters

Upgrades complete more reliably, reducing post upgrade configuration issues.

## Platform Reliability & Messaging (Server)

### What's New

:white_check_mark: **OC-3549: External Event Handling Improved**
Resolved an issue where formatting in external events could cause incorrect instance properties.

:white_check_mark: **OC-4607: Request Router Resilience Improvements**
Improved handling of database connection loss during initialization and cleanup.

:white_check_mark: **OC-5883: NetCom Message Reliability and Monitoring Enhancements**
Improved message handling during reconnections, prevented duplicate processing, enhanced debugging, and introduced a Message Buildup Monitor to detect and automatically recover from message backlogs. These improvements include a new Message Buildup Monitor that automatically detects when messages are accumulating and triggers recovery actions to restore normal processing. Administrators can configure monitoring thresholds via INI file parameters to optimize performance for their environment.

### Why This Matters

These improvements strengthen system reliability, reduce risk of message loss, and improve automatic recovery from connectivity issues.

## Solution Manager Improvements

### What's New

:eight_spoked_asterisk: **OC-3715: Faster Job Execution History**
Optimized Job Execution History for significantly faster load times and improved responsiveness.

:white_check_mark: **OC-3017: Improved Frequency Forecasting and Scheduling Stability**
Resolved issues affecting advanced frequency settings and forecasts.

:white_check_mark: **OC-3610: Batch User Updates More Reliable**
Updating batch users no longer unintentionally removes them from jobs.

:white_check_mark: **OC-3611: Multi Instance Schedule Stability**
Instance properties are now preserved correctly when changing schedules.

:white_check_mark: **OC-3639: Improved URL Handling**
Resolved an issue where long URLs could exceed browser limits.

:white_check_mark: **OC-3745: Server Options Cleanup Behavior Corrected**
Secondary settings now clear properly when primary settings are removed.

:white_check_mark: **OC-3779: Cross Reference Detection Improvements**
Cross references now correctly detect job names containing underscores.

:white_check_mark: **OC-3793: Report Timeout Reliability**
Resolved issues causing report timeouts.

:white_check_mark: **OC-3854: File Transfer Job Accuracy**
Start machine values now update correctly when source machines change.

:white_check_mark: **OC-3981: Agent Visibility Improvements**
Agent properties now display correctly during communication.

:white_check_mark: **OC-4145: Studio Job Creation Improvements**
Schedule names now populate correctly when adding jobs from Studio.

### Why This Matters

These improvements make scheduling, reporting, and job configuration more reliable while reducing troubleshooting time.

## REST API Improvements

### What's New

:white_check_mark: **OC-45: SAP BW Output Retrieval Fix**
Resolved an issue where request parameters were missing, preventing job output retrieval.

:white_check_mark: **OC-2883: Job History Endpoint Filtering Improvements**
API responses now correctly return matching jobs when multiple filters are applied.

:white_check_mark: **OC-4261: Database Connection Pool Stability**
Resolved an issue that could cause Solution Manager to hang due to connection pool exhaustion.

### Why This Matters

API integrations are more predictable and stable, reducing the risk of automation or reporting failures.

## ImpEx2 Web Service Improvements

### What's New

:white_check_mark: **OC-1906: Schedule Import Behavior Improvements**
Improved handling of schedule instance property merges and introduced a new Deploy rule for merging properties.

:white_check_mark: **OC-3683: Batch User Retrieval Stability**
Resolved issues retrieving batch users with special characters in names.

### Why This Matters

Deployments and imports are more reliable and predictable, reducing errors in schedule migrations.

## Documentation Updates

### What's New

:white_check_mark: **OC-3902: API Documentation Corrections**
Corrected Swagger documentation for property expression endpoints.

### Why This Matters

Clearer documentation helps teams build and maintain integrations more efficiently.

## OpCon 25.0.3

**NOTE**: Verify/Upgrade these components if applicable:
* **Enterprise Manager** - 25.0
* **ServiceNow** Connector - 21.4 or higher
* **WebServices** Connector - 21.2 or higher
* **Deploy** – 25.0.0 or higher

**2025 July**

## Installation Improvements

### What's New

:white_check_mark: **OC-3366: Deployment Script Reliability**
Resolved an issue where SQL scripts contained formatting errors that could cause execution failures.

### Why This Matters

Reduces risk of installation or upgrade failures.

## Solution Manager Improvements

### What's New

:white_check_mark: **OC-12: Log Page Permission Issue Resolved**
Resolved an issue where users were unable to view the log page unless they had both View App Logs and View Schedule Build Log permissions. Access now behaves correctly based on assigned permissions.

:white_check_mark: **OC-30: Multi-Instance Frequency Assignment Fixed**
Resolved an issue that prevented users from adding frequencies to multi-instance schedules.

:white_check_mark: **OC-52: Time Display Corrected in Studio**
Resolved an issue where 12:00 PM was incorrectly displayed as 0:00 PM when editing frequency values in Solution Manager Studio.

:white_check_mark: **OC-351: Frequency Cross-Reference Detection Fixed**
Resolved an issue where frequency cross-references were not detected when the frequency name contained a forward slash (/).

:white_check_mark: **OC-1826: Agent Filtering Improvements**
Resolved an issue where filtering agents by type returned no results for ACS and RPA agents.

:white_check_mark: **OC-2158: Job Save Issue with Sub-Expressions Resolved**
Resolved an issue that prevented jobs from being saved when they contained events with sub-expressions.

:white_check_mark: **OC-2795: Dependency Start Time Accuracy Improved**
Resolved an issue where jobs with dependencies and start offset times displayed incorrect start times.

:white_check_mark: **OC-2881: Recurring Instance Configuration Improvements**
Resolved an issue where insufficient space prevented entering recurring instance data in certain frequency configurations. Also corrected behavior requiring a valid Date/Time selection when using recurring instances.

:white_check_mark: **OC-2891: Master Job Dependency Frequency List Fixed**
Resolved an issue where the frequency list was not populated when adding dependencies to a master job in Studio.

:white_check_mark: **OC-3022: Studio View Button Behavior Corrected**
Resolved an issue where the View button was enabled when it should have been disabled in Studio.

:white_check_mark: **OC-3152: Encrypted Global Property Update Fixed**
Resolved an issue that prevented updating encrypted Global Properties without knowing the original value.

:white_check_mark: **OC-3253: Trigger Name Availability Issue Resolved**
Resolved an issue where previously used trigger names became unavailable across groups.

:white_check_mark: **OC-3268: SQL Job Type Batch User Handling Fixed**
Resolved an issue where SQL Job Types created in Solution Manager did not correctly store batch user information, which could cause jobs to fail to start.

:eight_spoked_asterisk: **OC-2843: Scheduling Message Resilience Improvements**
Added stronger scheduling message logic and enhanced debugging capabilities.

### Why This Matters

These improvements enhance scheduling reliability, improve Studio usability, and correct several configuration and filtering behaviors. Together, they reduce troubleshooting time, improve accuracy in scheduling and job configuration, and provide a more consistent and predictable user experience.

## REST API Improvements

### What's New

:white_check_mark: **OC-3284: Improved Error Messaging**
Clearer error messages returned for invalid Batch User API requests.

### Why This Matters

Developers can troubleshoot integrations faster and more accurately.

## ImpEx2 Improvements

### What's New

:white_check_mark: **OC-3092: Script Runner Matching Improvements**
Improved script runner matching logic to simplify deployments.

### Why This Matters

Deployments are more reliable and easier to manage.

## OpCon 25.0.2

**NOTE**: Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 25.0
* **ServiceNow** Connector - 21.4 or higher
* **WebServices** Connector - 21.2 or higher
* **Deploy** – 25.0.0 or higher

**2025 May**

## Solution Manager Improvements

### What's New

:eight_spoked_asterisk: **OC-2186: OAuth Support for SMTP Notifications**
Added OAuth support for SMTP, replacing Basic SMTP authentication that is being deprecated.

:white_check_mark: **OC-3024: Access Code Management Fix**
Resolved an issue preventing deletion of multiple access codes.

### Why This Matters

Improves security compliance and simplifies administration.

## OpCon 25.0.1

**NOTE**: Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 25.0
* **ServiceNow** Connector - 21.4 or higher
* **WebServices** Connector - 21.2 or higher
* **Deploy** – 25.0.0 or higher

**2025 March**

## Platform Reliability Improvements

### What's New

:white_check_mark: **OC-2499: Database Reconnection Improvements**
Prevented NotifyHandler from hanging during database disruptions.

:white_check_mark: **OC-2502: NetCom Initialization Stability**
Improved startup handling to prevent initialization errors.

### Why This Matters

Improves stability during service restarts and database interruptions.

## REST API Improvements

### What's New

:white_check_mark: **OC-22: OS2200 Job Details Accuracy**
Resolved an issue affecting completion status filtering.

### Why This Matters

Ensures more accurate reporting and job status visibility.

## OpCon 25.0.0

**NOTE**: Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 25.0
* **ServiceNow** Connector - 21.4 or higher
* **WebServices** Connector - 21.2 or higher
* **Deploy** – 25.0.0 or higher

**2025 March**

## Server Improvements

### What's New

:eight_spoked_asterisk: **OPCON-25853: Platform Runtime Upgrade**
OpCon has been upgraded to run on the .NET 9 runtime, improving platform performance, compatibility, and long-term supportability.

:white_check_mark: **OPCON-21285: Container Job Dependency Start Time Corrected**
Resolved an issue where jobs depending on a container job in a parent schedule could display incorrect start times.

:white_check_mark: **OPCON-23582: Cross-Schedule Dependency Start Time Accuracy Improved**
Resolved an issue where estimated start times were incorrect when jobs depended on jobs in different schedules.

:white_check_mark: **OPCON-24595: SMANotifyHandler Stability Improved**
Resolved an issue where SMANotifyHandler could become unresponsive due to a locked log file.

:white_check_mark: **OPCON-24956: NetCom Deadlock Resolved**
Resolved a deadlock condition in NetCom that could prevent certain agent types from being marked down after missed heartbeats.

:white_check_mark: **OPCON-25930: ACS Job Restart Reliability Improved**
Resolved an issue that could cause ACS jobs to fail on restart due to invalid references.

:white_check_mark: **OPCON-25969: ACS Variable Token Retention Fixed**
Resolved an issue where ACS integrations could lose variable tokens after a job completed.

:white_check_mark: **OPCON-25982: ACS Job Status Requests Corrected**
Resolved an issue where ACS job starts could request job status even after completion was already reported.

:white_check_mark: **OPCON-26144: RPA Communication Semaphore Error Resolved**
Resolved an issue that could trigger semaphore errors when communicating with an RPA agent.

### Why This Matters

These updates improve scheduling accuracy, strengthen communication reliability between components, and reduce the risk of jobs failing or services becoming unresponsive.

## Solution Manager Enhancements

### What's New

:eight_spoked_asterisk: **OPCON-20079: Improved z/OS Job Output Formatting**
Enhanced formatting of z/OS job output menu items for better readability and usability.

:eight_spoked_asterisk: **OPCON-23078: Email Requirement for User Accounts**
User accounts now require an email address to support password recovery workflows. Administrators can allow existing users to enter recovery emails at next login.

:eight_spoked_asterisk: **OPCON-23080: Forgot Password Workflow Added**
Added a "Forgot Password?" link to the login screen, allowing users to initiate password recovery securely.

:eight_spoked_asterisk: **OPCON-23082: Password Recovery Validation Workflow**
Added validation and guided steps to securely reset passwords using recovery codes.

:eight_spoked_asterisk: **OPCON-23094: Expanded Job Output Log Support**
Support has been added for non-text logs, including video logs, in job output.

:eight_spoked_asterisk: **OPCON-23095: RPA Licensing Logic Enforcement**
Updated licensing logic to support the newer LSAM ID model used by OpCon RPA.

:eight_spoked_asterisk: **OPCON-23096: RPA Script Runner Enhancements**
Added support for OpCon RPA script runners and script types in Script Repository workflows.

:eight_spoked_asterisk: **OPCON-23230: Save Daily Job Changes to Master**
Users can now push changes made to daily jobs directly to the associated master job.

:eight_spoked_asterisk: **OPCON-23234: Tag Management Permissions**
Introduced permissions to control access to the Tag Management view.

:eight_spoked_asterisk: **OPCON-23244: Reset Job Types from Studio**
Users can now reset supported job types directly from Studio.

:eight_spoked_asterisk: **OPCON-23245: Configurable Default Homepage**
Users can now define a default landing page when logging into Solution Manager.

:eight_spoked_asterisk: **OPCON-23392: MFT Force Download Option**
Users can now force downloads of filtered files in OpCon MFT.

:eight_spoked_asterisk: **OPCON-23393: Latest Script Version Support in ACS**
ACS jobs can now use the latest script version automatically.

:eight_spoked_asterisk: **OPCON-23662: Accessibility Improvements**
Accessibility enhancements were added across Solution Manager to better support WCAG standards.

:eight_spoked_asterisk: **OPCON-24678: User Behavior Reporting**
Added the ability to capture user behavior metrics.

:eight_spoked_asterisk: **OPCON-24683: Usage Analytics Collection**
Usage metrics including page counts and click behavior are now captured.

:eight_spoked_asterisk: **OPCON-25940: Job Selection Behavior Option**
Added a setting allowing selected jobs to be automatically unchecked after status updates.

:eight_spoked_asterisk: **OPCON-25961: MFT Output Archiving**
Added the ability to archive MFT job output.

:white_check_mark: **OPCON-19737: Machine Capability Validation Corrected**
Resolved an issue where a machine's capabilities were not validated when it was added to a machine group.

:white_check_mark: **OPCON-23224: Multi-Instance Job Creation Fixed**
Resolved an issue where users could not add jobs to daily multi-instance schedules.

:white_check_mark: **OPCON-24389: Machine Groups Panel Stability Improvements**
Resolved several issues affecting machine group layout, update behavior, and navigation controls on the Agents page.

:white_check_mark: **OPCON-24390: Agent Filter URL Accuracy Fixed**
Resolved an issue where filtered agent status was not correctly reflected in URL query parameters.

:white_check_mark: **OPCON-24394: Agent Filter Reset Behavior Fixed**
Resolved an issue where clearing a machine group filter did not restore agents not assigned to a group.

:white_check_mark: **OPCON-24405: Application Log Archiving Fixed**
Resolved an issue where application logs were not properly removed or archived.

:white_check_mark: **OPCON-24492: MFT Agent Default Values Corrected**
Resolved an issue where default values were inconsistent when creating a new OpCon MFT agent.

:white_check_mark: **OPCON-24512: Retry Settings Persistence Fixed**
Resolved an issue where retry-on-failure values were removed after updating a daily job.

:white_check_mark: **OPCON-24563: Service Request Permission Enforcement Corrected**
Resolved an issue allowing users to view jobs without the proper permissions.

:white_check_mark: **OPCON-24637: Episys Quote Handling Fixed**
Resolved an issue where double quotes were mishandled in Episys Answer Prompt jobs.

:white_check_mark: **OPCON-24949: Agents Page Timeout Fixed**
Resolved an issue causing the Agents page to time out after selecting an agent.

:white_check_mark: **OPCON-25103: Daily Jobs Loading Issue Resolved**
Resolved an issue where certain jobs caused errors when loading Daily Jobs from the Operations page.

:white_check_mark: **OPCON-25111: Role Update Handling Fixed**
Resolved an issue where a role could not be updated if a machine group it referenced was deleted.

:white_check_mark: **OPCON-25150: Agent Page Filter Persistence Corrected**
Resolved an issue where column filtering reset unexpectedly when revisiting the Agents page.

:white_check_mark: **OPCON-25151: Resource Permission Update Fixed**
Resolved an issue where assigning "Can Update" access to a resource did not work as expected.

:white_check_mark: **OPCON-25158: Daily Job Frequency Offset Retention Fixed**
Resolved an issue where frequency offset values were cleared after a second save.

:white_check_mark: **OPCON-25159: Master Job Permission Enforcement Corrected**
Resolved an issue where users with privileges in &lt;All Departments&gt; could incorrectly modify master jobs.

:white_check_mark: **OPCON-25736: ACS Integration Selection Fixed**
Resolved an issue preventing users from selecting an ACS Integration as a Script Runner OS type when multiple integrations were installed.

:white_check_mark: **OPCON-25757: Notification Trigger Validation Fixed**
Resolved an issue where an incorrect error message appeared when testing notification triggers.

:white_check_mark: **OPCON-25786: Daily Job Save During ACS Load Fixed**
Resolved an issue preventing daily jobs from being saved while ACS schema loading was in progress.

:white_check_mark: **OPCON-25799: Notification Trigger Group Pagination Fixed**
Resolved an issue where additional notification groups were not loading correctly when scrolling.

:white_check_mark: **OPCON-25798: Notification Trigger Delete Button Behavior Fixed**
Resolved an issue where the delete button was enabled while creating a new trigger.

:white_check_mark: **OPCON-25832: Machine and Machine Group Validation Fixed**
Resolved validation issues on Master Jobs and Daily Jobs definition pages.

:white_check_mark: **OPCON-25845: Workflow Node Positioning Fixed**
Resolved an issue causing workflow nodes to overlap due to incorrect positioning.

:white_check_mark: **OPCON-25846: Script Runner Memory Leak Fixed**
Resolved a memory leak issue when interacting with large databases on the script runners page.

:white_check_mark: **OPCON-25849: Accessibility and UI Adjustments**
Various UI elements were adjusted to improve accessibility and 508 compliance.

:white_check_mark: **OPCON-25851: Deploy Script Dialog Label Corrected**
Resolved a labeling issue in the deploy script dialog.

:white_check_mark: **OPCON-25856: Department Selection List Corrected**
Resolved an issue where &lt;All Departments&gt; was incorrectly available in certain master job selections.

:white_check_mark: **OPCON-25864: ACS Task Switching Stability Fixed**
Resolved an issue where Solution Manager could crash when switching between certain ACS task types.

:white_check_mark: **OPCON-25865: ACS Job Cleanup Fixed**
Resolved an issue preventing ACS jobs from being fully cleaned up after deletion.

:white_check_mark: **OPCON-25878: Department Visibility Enforcement Fixed**
Resolved an issue where users could see departments they did not have access to.

:white_check_mark: **OPCON-25896: JCL Data Display Fixed**
Resolved an issue where JCL data was not displayed for daily and master jobs.

:white_check_mark: **OPCON-25905: Batch User Editing Performance Improved**
Improved performance when editing batch users.

:white_check_mark: **OPCON-25906: Named Instance Button State Corrected**
Resolved an issue where the Add Named Instance button appeared enabled in read-only mode.

:white_check_mark: **OPCON-25907: Script Exit Code Setting Update Fixed**
Resolved an issue where exit code settings were not properly updated in MS SQL Script jobs.

:white_check_mark: **OPCON-25913: Studio Copy Cancel Behavior Fixed**
Resolved an issue where canceling a copy operation prevented schedules from loading.

:white_check_mark: **OPCON-25914: Migration Query Timeout Increased**
Increased query timeout values during migrations from OpCon 24.1.

:white_check_mark: **OPCON-25917: Studio Cancel Action Error Fixed**
Resolved an issue where canceling actions in Studio generated errors.

:white_check_mark: **OPCON-25924: Calendar Selection Persistence Fixed**
Resolved an issue where selecting dates in a new year removed selections from previous years.

:white_check_mark: **OPCON-25939: Multi-Instance Job History Display Fixed**
Resolved an issue where execution history appeared empty for multi-instance jobs.

:white_check_mark: **OPCON-25954: Web Services Job Update Stability Improved**
Resolved an issue where updating certain Web Services job details caused errors.

:white_check_mark: **OPCON-25955: Database Field Length Increased**
Increased character limits on certain database fields to support larger values.

:white_check_mark: **OPCON-25979: Tag Manager Job Visibility Fixed**
Resolved an issue where some tagged jobs were not visible to users.

:white_check_mark: **OPCON-26016: Save Daily Job and Push to Master Fixed**
Resolved an issue affecting the Save Daily Job and Push to Master Job function.

:white_check_mark: **OPCON-26026: Notification Group Checkbox State Fixed**
Resolved an issue where checkbox values were incorrect on paginated pages.

:white_check_mark: **OPCON-26049: Category Management Pagination Fixed**
Resolved an issue where only the first 25 groups were displayed.

:white_check_mark: **OPCON-26050: ACS Nested Field Handling Fixed**
Resolved an issue where nested field values were not processed correctly.

:white_check_mark: **OPCON-26072: Agents Page Permission Issue Fixed**
Resolved an issue preventing some users from viewing the Agents page.

:white_check_mark: **OPCON-26075: ACS Agent Details Page Reload Fixed**
Resolved an issue where RJSF did not reload when switching applications.

:white_check_mark: **OPCON-26093: SQL Other DB Master Job Creation Fixed**
Resolved an issue preventing creation of certain SQL master jobs.

:white_check_mark: **OPCON-26103: ACS API Machine Name Handling Fixed**
Resolved an issue where the API did not correctly use the machine NetComName.

### Why This Matters

These fixes improve scheduling reliability, user interface stability, permissions accuracy, and workflow behavior across Solution Manager, reducing errors and making day-to-day administration more predictable and efficient.

## REST API

### What's New

:eight_spoked_asterisk: **OPCON-25859: Machine Endpoint Behavior Updates**
Updated Machine endpoints to require explicit parameters and full group objects, improving clarity and consistency for integrations.

:eight_spoked_asterisk: **OPCON-25012: HSTS Security Headers Added**
API responses now include HSTS headers to enforce HTTPS connections.

:white_check_mark: **OPCON-25738: Delete Daily Job Validation Improvements**
Improved validation for job and schedule names.

:white_check_mark: **OPCON-25740: Update Schedule Status Response Corrected**
Resolved an issue where success messages were returned even when errors occurred.

:white_check_mark: **OPCON-25744: Failed Jobs Endpoint Stability Improved**
Added null reference handling to prevent API errors.

:white_check_mark: **OPCON-26153: MFT Agent Communication Fixed**
Resolved an issue where the MFT agent could stop communicating after install or upgrade.

### Why This Matters

These changes improve integration reliability, strengthen API security, and make automation and third-party integrations more predictable.

## ImpEx2 Web Service

### What's New

:eight_spoked_asterisk: **OPCON-25933: Job Import Improvements**
Enhanced job import behavior to better support split deployments and script metadata handling.

:white_check_mark: **OPCON-25144: Duplicate Role Handling Fixed**
Resolved an issue where duplicate roles could cause deployment failures.

:white_check_mark: **OPCON-25833: Script Role Association Fixed**
Resolved issues assigning roles during script extract and deployment.

:white_check_mark: **OPCON-26097: BIS Job Deployment Fix**
Resolved an issue where BIS RunId values were reset incorrectly during deployment.

:white_check_mark: **OPCON-26137: Schedule Privilege Preservation Fixed**
Resolved an issue where schedule privileges could be lost due to role name casing differences.

### Why This Matters

These updates make deployments more reliable, reduce migration risks, and improve consistency when promoting schedules and scripts between environments.

## Documentation

### What's New

:white_check_mark: **OPCON-25842: Job Tags API Documentation Updated**
Updated API documentation for jobTags endpoints.

:white_check_mark: **OPCON-25843: Script Runner Documentation Corrected**
Fixed documentation for posting new script runners.

### Why This Matters

Clearer documentation helps administrators and developers implement integrations more quickly and with fewer errors.
