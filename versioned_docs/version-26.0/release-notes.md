---
sidebar_label: "Release Notes"
doc_type: conceptual
---

# OpCon Release Notes

This page lists changes for each OpCon release, organized by release version. Each entry is prefixed with one of the following indicators:

- :eight_spoked_asterisk: - New feature or enhancement
- :white_check_mark: - Bug fix

Compatibility notes at the start of each version identify companion components that require updating before or alongside that OpCon release.

### OpCon 26.0.6

**NOTE:** Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 26.0
* **ServiceNow Connector** - 21.4 or higher
* **WebServices Connector** - 21.2 or higher
* **Deploy** - 26.0.0 or higher
* **Relay** - 25.1.1 or higher

**2026 December**

---

## INSTALLATION

### WHAT'S NEW

:white_check_mark: **OC-8623: Minor upgrades update all OpCon components** Fixed an issue where a minor upgrade left the SAM, ENS, DoBatch and utility programs at their previous version because the installer dropped those components during the upgrade.

:white_check_mark: **OC-8505: Installer connectivity check works with ODBC Driver 18** Fixed an issue where the OpCon installer failed its SQL Server connectivity check when ODBC Driver 18 was installed.

:white_check_mark: **OC-7650: INI file settings are preserved during upgrades** Fixed an issue where an OpCon upgrade or repair overwrote existing ini files and cleared the database credentials in SMAODBCConfiguration.dat.

:white_check_mark: **OC-7607: Install OpCon with ODBC Driver 18** Fixed an issue where the OpCon installer failed SQL Server SSL validation when ODBC Driver 18 was installed.

### WHY THIS MATTERS

These fixes make OpCon installations and upgrades more reliable, including environments that use ODBC Driver 18, and keep your customized INI settings and installed components intact.

---

## CORE ENGINE & INFRASTRUCTURE

### WHAT'S NEW

:eight_spoked_asterisk: **OC-8778: Requests can no longer overload the API or SAM** Improved protection against denial of service by adding time and size limits to regular expression checks, date ranges and expression evaluation.

:eight_spoked_asterisk: **OC-7875: API requests are rate limited** Implemented API rate limiting.

:white_check_mark: **OC-9147: Expr() keeps trailing backslashes in property values** Fixed an issue where the Expr() function dropped the trailing backslash from the evaluated result of a property expression, causing File Transfer jobs whose destination was built with Expr() to fail.

:white_check_mark: **OC-9141: Jobs waiting on a deleted job are released** Fixed an issue where the $JOB:DEL event did not release the jobs that were waiting on the deleted job.

:white_check_mark: **OC-9019: Save Daily to Master no longer copies the MFT run ID** Fixed an issue where saving a daily job to master, copying a job or schedule, or copying a master job copied the OpCon MFT run ID, causing later MFT jobs to restart a previous transfer run instead of starting a new one. The upgrade also removes any MFT run IDs already stored on MFT master jobs.

:white_check_mark: **OC-9011: MFT jobs no longer restart stale runs after a schedule build** Fixed an issue where a schedule build copied the OpCon MFT run ID from the master job to the daily job, causing the MFT job to restart a previous transfer run and complete without transferring files.

:white_check_mark: **OC-8995: CloudEvents without a time attribute trigger their actions** Fixed an issue where CloudEvents without a time attribute were archived but not triggered.

:white_check_mark: **OC-8992: Expired schedule build requests are discarded after a server reboot** Fixed an issue where SAM schedule build requests, both automatic builds and builds queued by schedule build events, that expired during a server reboot or outage were still processed when SMARequestRouter restarted, building schedules for past dates or for days that were already built. SMARequestRouter now removes these expired requests at startup, including Overwrite existing requests for a day that already exists, and SAM logs a lost action alert for each removed request. The day check uses the schedule name, so an expired build for a named instance is also removed when that schedule is already built for that day.

:white_check_mark: **OC-8945: SAP jobs connect with passwords longer than 15 characters** Fixed an issue where SAP job definitions could not connect when the SAP login password was longer than 15 characters. SAPQueryProcessor now uses AES encryption for the SAP user and password.

:white_check_mark: **OC-8915: Archive and purge job history with HISTORY requests** Fixed SMAProcessor HISTORY requests (archive and purge of job history), which always failed with "ExecuteReader requires an open and available Connection". Note: HISTORY jobs that were failing will now run and archive or purge history; review them before upgrading.

:white_check_mark: **OC-8817: OpCon containers shut down gracefully** Stopping an OpCon container (docker stop or Kubernetes pod termination) now shuts the OpCon services down gracefully within seconds instead of the container being force-killed. On 23.0.x, a normal stop is no longer logged as a crash. A new optional SHUTDOWN_TIMEOUT environment variable limits how long the stop waits.

:white_check_mark: **OC-8802: LSAM connections are no longer dropped at SMANetCom startup** Fixed an issue where a logging error during SMANetCom startup could permanently stop communication with one or more agents until SMANetCom was restarted.

:white_check_mark: **OC-8758: CPU usage stays steady during schedule builds** Fixed an issue where CPU usage spiked during schedule builds because a new SMASchedMan process was started for every build request. Build requests are now processed by a pool of reusable SMASchedMan workers.

:white_check_mark: **OC-8749: LDAP synchronization handles unreadable Active Directory entries** Fixed an issue where a single unreadable directory entry stopped the entire SMALDAPMon synchronization without details. Unreadable entries are now logged and skipped.

:white_check_mark: **OC-8718: BIRT and audit requests are not delayed by bulk builds** Fixed BIRT and AUDIT requests so that they dispatch ahead of bulk builds.

:white_check_mark: **OC-8697: View every Self Service execution in the history** Fixed an issue in Solution Manager where the Executions history of a Self Service button displayed only the first 50 executions, the Date and Progress columns could not be sorted, and row text was colored by status. The history now lists every execution returned by the API in a scrollable grid, the Date and Progress columns sort ascending and descending, and status color is applied only to the status icon and the progress bar.

:white_check_mark: **OC-8677: JORS list and file requests are dispatched promptly** SMARequestRouter now dispatches JORS LIST/FILE requests (EM and SM) ahead of the priority lane.

:white_check_mark: **OC-8636: MFT jobs no longer restart stale transfer runs** Fixed an issue where an OpCon MFT job could restart a stale transfer run copied from its master job and complete successfully without transferring any files. The MFT run ID is no longer copied between master and daily jobs during schedule builds, Save Daily to Master, or job and schedule copies.

:white_check_mark: **OC-8617: REST API is protected against SQL injection through job names** Fixed a security issue where the job name in a daily job id sent to the REST API (dailyGraphEdges jobIds, dailyJobs ids, and the threshold/resource dependency routes) was placed directly into SQL. Job ids are now bound as query parameters; a request whose job name contains an apostrophe returns an empty result or 404 instead of an error.

:white_check_mark: **OC-8616: Sub-schedule builds are dispatched ahead of bulk builds** Fixed an issue where sub-schedule build requests (BUILDSUB) were dispatched in strict request order behind the daily auto-build backlog, delaying container jobs by up to an hour; SMARequestRouter now dispatches sub-schedule builds and user-initiated builds and deletes ahead of bulk schedule builds, as it did before 25.1.0.

:white_check_mark: **OC-8610: Notifications keep processing when job names are long** Fixed an issue where SMANotifyHandler stopped processing all notifications when an internal schedule build, check or delete event produced a job name longer than 150 characters. Such names are now shortened to fit, and a notification that still cannot be written is set aside and logged instead of being retried on every poll.

:white_check_mark: **OC-8427: Offset Interval jobs no longer fail schedule builds** Fixed an issue where Offset Interval jobs caused schedule builds to fail.

:white_check_mark: **OC-8368: TX2 messages are no longer orphaned under the Default group** Fixed TX2 rows being orphaned under `<Default>` (SAM NetCom stamping).

:white_check_mark: **OC-8361: SSO settings save is protected against SQL injection** Fixed a vulnerability by parameterizing the SSO settings save query (SsoDeleteAndInsertQuery).

:white_check_mark: **OC-8349: Open schedules in Studio after upgrading** Fixed an issue where Studio returned an HTTP 500 error for all schedules after upgrading from an older version due to a database schema mismatch in workflow coordinates.

:white_check_mark: **OC-8195: Log file requests no longer over-allocate memory** Fixed an issue where `GET /api/logs/{filePath}` allocated the whole requested range before rejecting a "to" value beyond the end of the file.

:white_check_mark: **OC-8194: Vision statistics no longer block the scheduler** Fixed an issue with the Vision master-statistics query blocking the scheduler.

:white_check_mark: **OC-8178: SAM no longer waits indefinitely on undispatched builds** Fixed an issue where SAM waited indefinitely on a schedule build request that SMARequestRouter never dispatched.

:white_check_mark: **OC-8161: Schedule and job actions are no longer lost if SAM stops** Schedule actions (Hold, Release, Start, Close) and job Add/Delete requests from the REST API or Solution Manager could be silently lost if SAM stopped before applying them. SAM now keeps each request on record until the action is applied and recovers any request still in flight on restart.

:white_check_mark: **OC-8154: REST API service restarts cleanly** Fixed an issue where restarting the SMAOpConRestApi service could hang during shutdown.

:white_check_mark: **OC-8143: REST API memory usage stays stable** Fixed an issue where the REST API memory usage grew to several gigabytes when processing large request or response bodies.

:white_check_mark: **OC-8130: Sub-schedule builds are no longer left undispatched** Fixed an issue where SMARequestRouter never dispatched some BUILDSUB requests issued by SAM, causing container jobs to wait indefinitely for their subschedules to build.

:white_check_mark: **OC-8088: Renaming a batch user no longer clears file transfer jobs** Fixed an issue where renaming a batch user cleared the user on file transfer jobs of another platform.

:white_check_mark: **OC-8073: See an accurate description for the SAPQueryProcessor log** Fixed an issue where the Log File Details page in Solution Manager showed the file name instead of a description for the SAPQueryProcessor log.

:white_check_mark: **OC-8072: Add new machines to machine notification groups** Added a fix for unblocking notification group saves after a machine is deleted.

:white_check_mark: **OC-8064: Report filters are protected against SQL injection** Fixed a SQL injection vulnerability where report filters on numeric columns embedded unvalidated filter values in the generated query. Numeric filter values are now validated and rejected with a validation error if they are not numeric.

:white_check_mark: **OC-8053: Schedule builds recover from brief database interruptions** Fixed an issue where a database connection interruption at the end of a schedule build could make the build fail or block the schedule from being rebuilt for up to 10 minutes. SchedMan now retries releasing its build lock instead of failing on the first interruption.

:white_check_mark: **OC-8028: View job output from Job History for multi-instance jobs** Fixed an issue where Job Output could not be opened from the Job History view for multi-instance jobs.

:white_check_mark: **OC-8021: File Transfer jobs require source and destination details** Fixed an issue where the REST API accepted File Transfer master jobs without file transfer details. Such jobs are now rejected, and existing incomplete jobs no longer cause read requests to fail.

:white_check_mark: **OC-8019: Job start messages resume after a SQL Server connection interruption** Fixed an issue where SMANetCom stopped sending job start messages to agents after a brief interruption of its SQL Server connection, leaving jobs in Start Attempted until the service was restarted. SMANetCom now detects the closed connection and reconnects automatically.

:white_check_mark: **OC-8013: Report exports are better protected** Added validation to the reporting export path and guarded against unknown report types.

:white_check_mark: **OC-7947: See all frequencies when editing Master Jobs** Fixed an issue where the job frequency list on the Master Job screens did not show all frequencies defined for the schedule.

:white_check_mark: **OC-7918: Reporting filters are validated and use the SAM time zone** Added a fix for validating reporting filter comparers and resolving date filters in the SAM time zone.

:white_check_mark: **OC-7895: Reuse report datetime values as filters** Fixed an issue where datetime filters on the Job Dependencies and Documentation report were read as UTC while the report returned server local times, so a value shown in the report could not be used as a filter value. Bare filter values are now read as server local time, and the greater than and less than comparers no longer return every row.

:white_check_mark: **OC-7885: Non-admin roles can view scripts again** Fixed an issue where non-admin roles that inherit privileges for all scripts could no longer see or use scripts in Solution Manager.

:white_check_mark: **OC-7677: Filter reports on column names that contain spaces** Fixed an issue where the REST API returned an error when filtering reports on columns whose names contain spaces.

:white_check_mark: **OC-7617: Connect to a reporting database on a named SQL Server instance** Fixed an issue where the Reporting Database connection required a port number. The default port is no longer added for named SQL Server instances.

:white_check_mark: **OC-7447: Schedule builds recover after a database connection loss** Fixed an issue where schedule builds failed after a transient loss of the database connection because SMARequestRouter stopped processing requests until it was restarted.

:white_check_mark: **OC-7359: Notification Handler recovers from database lock contention** Improved Notification Handler resilience when the OpCon database experiences temporary lock contention. The Notification Handler now recovers automatically from short-lived database blocking instead of being terminated by Servman after extended waits. When a lock wait times out, the Notification Handler also logs the session that held the lock. This diagnostic requires the VIEW SERVER STATE permission, which the OpCon database logins receive from the installer; if it has been revoked, the diagnostic is skipped with a log message and notification processing is not affected.

:white_check_mark: **OC-7321: TLS connections work when the client certificate serial number is empty** Fixed an issue where JORS requests and agent connections over TLS could fail with a "Client Certificate with Serial Number not found in repository" error when the TLS client certificate serial number was set to an empty value. An empty value is now treated the same as no client certificate.

:white_check_mark: **OC-7245: See the correct description for the SMANetComTrace log** Fixed an issue where the Log File Details page in Solution Manager showed the SMANetCom log description for the SMANetComTrace log.

:white_check_mark: **OC-6184: LSAM connections are no longer lost at SMANetCom startup** Fixed an issue where LSAM machine connections could be permanently lost at SMANetCom startup when multiple machines connected simultaneously, requiring a service restart to recover (Collection was modified; enumeration operation may not execute).

:white_check_mark: **OC-5133: SAM pulse continues when daylight saving time ends** Fixed an issue where SAM stopped updating its pulse for about an hour when daylight saving time ended, which caused false OpCon down alerts in cloud monitoring. SAM interval timers, including the pulse and audit archival, now run on UTC so the clock change no longer stalls them.

:white_check_mark: **OC-2704: Instance property values are trimmed of whitespace** Fixed an issue where instance property values entered on a master job were not trimmed of leading and trailing whitespace, causing property lookups on the daily job to fail.

### WHY THIS MATTERS

These updates harden the REST API and reporting against SQL injection and denial-of-service, and make schedule builds, job processing, notifications, MFT transfers and LSAM connectivity more resilient, so your automation keeps running through restarts, daylight saving changes and brief database interruptions.

---

## SOLUTION MANAGER

### WHAT'S NEW

:eight_spoked_asterisk: **OC-8367: Improved login failure message when an account is disabled** Solution Manager now shows a specific message when a login fails because the user's account is disabled. The user detail screen and user list now show an Enabled or Disabled status.

:eight_spoked_asterisk: **OC-7909: Revoked or expired sessions end cleanly** Added automatic log out and redirection to the login page when the API rejects the session token.

:eight_spoked_asterisk: **OC-7874: Solution Manager cookies include security flags** Improved security by adding HttpOnly and SameSite flags to the cookies set by Solution Manager.

:eight_spoked_asterisk: **OC-7873: Disabled or deleted users can no longer use existing sessions** Improved security by invalidating a user's active session tokens when the user account is disabled or deleted, including Windows sign-in sessions.

:eight_spoked_asterisk: **OC-7495: Choose an end step when restarting z/OS jobs** Added support for specifying an end step when restarting z/OS jobs in Solution Manager, matching the restart options available in Enterprise Manager.

:white_check_mark: **OC-8991: Generated passwords are copied to the clipboard only on request** Generated passwords are now copied to the clipboard only when you choose Yes.

:white_check_mark: **OC-8958: Filter the Agents list by Type across all pages** Fixed an issue where the Type filter on the Agents list in Solution Manager applied only to the current page instead of all agents.

:white_check_mark: **OC-8930: Failed schedule deletes are reported correctly** Studio no longer reports a failed schedule delete as successful.

:white_check_mark: **OC-8854: Studio keeps dependency lines after using the browser Back button** Fixed an issue where reopening a schedule in Studio with the browser Back button did not draw dependency lines and re-laid out the nodes.

:white_check_mark: **OC-8827: SAM updates its UTC offset after daylight saving time changes** SAM now updates its stored UTC offset after daylight saving time changes.

:white_check_mark: **OC-8725: Calendar dates display in order and Calendar Cleanup follows your choice** Fixed calendar dates so they display in chronological order, and Calendar Cleanup now acts on the chosen option.

:white_check_mark: **OC-8602: MFT agent requests no longer time out** Fixed an issue where MFT agent requests, such as loading the endpoints list when editing an MFT job, could time out and return errors for agents with a large number of assigned jobs. Looking up the MFT agent no longer loads every daily and master job assigned to it. The PUT and POST api/machines responses no longer include the agent's assigned daily and master job lists. Use GET api/machines with includeAssignedDailyJobs or includeAssignedMasterJobs to retrieve them.

:white_check_mark: **OC-8588: See which Daily Schedule dependencies are hidden** Fixed an issue where the Daily Schedule dependency diagram silently omitted dependencies on jobs the user does not have permission to view, such as predecessors in another schedule. These dependencies are now indicated on the job with a "Dependency(s) Not Shown" icon, and users with only the View Jobs in Daily Schedules privilege now see dependency links in the diagram.

:white_check_mark: **OC-8405: Manage Groups Save stays disabled until you make a change** Fixed an issue in Solution Manager under Library > Notification Triggers > Manage Groups where the Save button was enabled as soon as you selected a notification group. It now stays disabled until you change something.

:white_check_mark: **OC-8399: Job Executions History loads quickly for high-volume jobs** Fixed Job Executions History timing out or taking minutes to load for high-volume jobs over wide date ranges. The fix has two parts. The upgrade itself installs the new code and takes no longer than before; nothing is slower afterwards. The full speed-up requires a one-time reorganization of the job history tables (HISTORY and HISTORY_AUX), which the upgrade no longer performs automatically because it can take hours on a large database. Run it at a time of your choosing, with OpCon running, using the `HISTORY_KeyReorder_Online.sql` script installed with the database scripts (in the Database folder of the OpCon installation, or /app/Database in a container). It is resumable, can be stopped and restarted, and reports progress with `EXEC dbo.SMA_HISTORY_KEY_REORDER @Action = 'STATUS'`. Once it completes, the API switches to the faster queries by itself within five minutes; no restart is needed. Until it has run, Job Executions History keeps its previous performance. Sites that prefer to reorganize during the upgrade window can insert the row `('HISTKEYREORDER','UPGRADE')` into OPCON_INFO before upgrading. Also in this release: the total shown for very large result sets is an estimate and is labelled as such; sorting a single job's history by schedule or job name now orders by date; one click of Filter now sends one request.

:white_check_mark: **OC-8380: View the Schedule and Job History report with the Maintain Job History privilege** Fixed an issue where users with the Maintain Job History privilege could not view the Schedule and Job History report.

:white_check_mark: **OC-8369: Select a date or daily schedule in Operation View after upgrading** Fixed an issue where, after upgrading to OpCon 26.0.5, selecting a date or daily schedule in Operation View could show "Unable to retrieve the schedule verification result".

:white_check_mark: **OC-8189: Save notification groups that contain deleted schedules or jobs** Fixed an issue where Schedule and Job notification groups containing a deleted schedule or job could not be saved.

:white_check_mark: **OC-8184: Machine notification groups show and save their own settings** Switching between Machine notification groups in Solution Manager could show the previous group's selection, and saving would write it to the new group. Each group now shows and saves only its own settings, including the Included/Excluded option.

:white_check_mark: **OC-8136: Reopen the Columns panel right after hiding a column** Fixed an issue on the Operations → Processes Schedule and Job grids where, after you hid a column, the Columns button could stop responding for up to about 30 seconds.

:white_check_mark: **OC-8123: View execution history for multi-instance jobs** Fixed an error that would occur when viewing a multi-instance job's execution history.

:white_check_mark: **OC-8102: Schedule builds process without an instance restart** Fixed an issue with SKDBLD requests handled by SMARequestRouter.

:white_check_mark: **OC-8070: Solution Manager no longer sends user data to Gainsight** Removed Gainsight tracking from Solution Manager so that no user activity data is sent to the third-party analytics service.

:white_check_mark: **OC-8020: Update Embedded Script job definitions in Solution Manager** Fixed an issue where a master job's action could not be changed to or from Embedded Script, and updating a master job deleted job properties that had not changed.

:white_check_mark: **OC-8008: Filter the Job Executions History page reliably** Fixed a filtering issue and other minor defects on the Job Executions History page.

:white_check_mark: **OC-8002: New Vision cards no longer default to every role** Fixed an error where a new Vision card defaulted to every role.

:white_check_mark: **OC-7978: Filter and sort the Processes and Agents grids accurately** Fixed case-sensitive filters and non-deterministic sorting.

:white_check_mark: **OC-7908: Job Execution History loads without timing out** Fixed an issue with the Job Execution History page timing out from unbounded requests.

:white_check_mark: **OC-7903: Change the User Input Type on self-service buttons** Fixed an issue with the UI crashing to a white screen when changing the "User Input Type" on a self-service button.

:white_check_mark: **OC-7884: Toggle the Schedule view without locking the UI** Fixed an issue with the schedule toggle locking the UI.

:white_check_mark: **OC-7883: Save Master Jobs after turning off Finish OK frequency settings** Fixed an issue where turning off the Latest Run Time or Number of Runs options under Finish OK Restart on a frequency caused a null error and prevented the master job from being saved.

:white_check_mark: **OC-7877: Select roles in Self Service button settings** Fixed an issue with roles not appearing in Self Service button settings.

:white_check_mark: **OC-7765: Copy script versions without a false unsaved-changes prompt** Fixed a false unsaved-changes prompt on Copy Version for scripts with CRLF line endings.

:white_check_mark: **OC-7746: Select notification triggers after a user is renamed** Fixed an issue by resetting notification trigger event credentials when a user is renamed.

:white_check_mark: **OC-7661: Delete invalid tags without closing the Master Job Definition page** Fixed an issue where deleting an invalid tag would close the Master Job Definition page.

:white_check_mark: **OC-7655: Schedules no longer start before their build is complete** Fixed an issue where a schedule could start before its build was complete, causing jobs to run before their dependencies were created.

:white_check_mark: **OC-7594: Receive an error when tag fields contain special characters** Fixed an issue with tag fields containing special characters showing as saved without an error.

:white_check_mark: **OC-7561: Set multi-instance schedule properties in French** Fixed the "Add Property Set" button disappearing in the French locale.

:white_check_mark: **OC-7560: Use semicolons in Reporting Database passwords** Fixed an issue with the Reporting Database erroring on passwords containing semicolons.

:white_check_mark: **OC-7552: Select rows naturally in daily grids** Fixed clicking behavior on a row in the daily jobs, daily schedules, or date operations grids.

:white_check_mark: **OC-7261: Master Job report is populated after a reporting sync** Fixed a data conversion error in the Reporting Service master job extract that left the Master Job report empty after a reporting sync. This fix was included in 26.0.5 but omitted from its release notes.

:white_check_mark: **OC-7140: See all frequencies in master schedules** Fixed an issue with being unable to see all frequencies on the master schedules page.

:white_check_mark: **OC-7085: Cross-schedule dependencies resolve for every instance** Fixed an issue where, when a multi-instance schedule ran a sub-schedule through a container job, a job's dependency on a sub-schedule job pointed every instance at the first instance's sub-schedule. Each instance's dependencies now resolve to its own sub-schedule occurrence.

:white_check_mark: **OC-4866: Filter and arrange report columns reliably** Fixed several report issues in Solution Manager, including filters returning incorrect results and column order being reset after sorting or filtering.

:white_check_mark: **OC-2839: Advanced frequency dates apply at build time** Fixed an issue with applying advanced frequency include/exclude dates at build time.

:white_check_mark: **OC-160: Only one index defragmentation job runs** Fixed an issue where the SMAUtility install script created a duplicate index defragmentation job. The legacy SMA DBCC Index Defrag job is now disabled.

:white_check_mark: **OC-55: ACS job definitions handle uninstalled integrations** Fixed ACS job definition page handling when an integration is uninstalled.

### WHY THIS MATTERS

These changes make day-to-day work in Solution Manager smoother and more reliable, with sessions that end cleanly, stronger security for sessions and cookies, more accurate grids, filters, reports and notification groups, and faster, clearer job history and dependency views.

---

## IMPEX2 WEB SERVICE

### WHAT'S NEW

:white_check_mark: **OC-8713: Unauthenticated requests return 401** Fixed an issue where an unauthenticated request to a connected ImpEx2 REST API resource returned HTTP 500 instead of 401.

### WHY THIS MATTERS

This fix gives ImpEx2 REST API clients the correct 401 response when a request is not authenticated, making authentication problems easier to identify.

---

## UTILITIES

### WHAT'S NEW

:white_check_mark: **OC-8705: Database maintenance jobs run with ODBC Driver 18** Fixed an issue where SMAUtility database jobs failed when ODBC Driver 18 and the latest version of SQLCMD were installed.

### WHY THIS MATTERS

This fix keeps the SMAUtility database maintenance jobs running on systems that use ODBC Driver 18.

---

## OpCon 26.0.5

**NOTE**: Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 26.0
* **ServiceNow** Connector – 21.4 or higher
* **WebServices** Connector – 21.2 or higher
* **Deploy** – 26.0.0 or higher
* **Relay** - 25.1.1 or higher

2026 July

#### Server

:white_check_mark: **OC-5760**: Fixed an issue where [[SI.PROPERTY]] expressions resolved against the wrong schedule instance when multiple schedules shared the same name and date.

:white_check_mark: **OC-6266**: Fixed a deprecated syntax issue to allow Switch Mirror operations to complete successfully on modern SQL Server versions.

:white_check_mark: **OC-6746**: Improved the reporting service's performance significantly by managing data storage to keep it to a minimum, resulting in fixing the timeout issues during the ETL process.

:white_check_mark: **OC-7249**: Fixed an issue with ACS getting bad escape sequences.

#### Solution Manager

:white_check_mark: **OC-2787**: Fixed an issue where creating a new SAP job from the Daily Job Definition page failed with a constraint violation. The OpCon schedule name and job name were missing from the JobCreate request, causing the SAP LSAM to return incomplete data that resulted in a null schedule ID on insert.

:white_check_mark: **OC-4366**: Fixed some display issues related to sub-schedule in Studio Canvas.

:white_check_mark: **OC-4677**: Fixed an issue where the ACS machine dropdown became empty when navigating back to the page.

:white_check_mark: **OC-5424**: Fixed an issue where a Self Service with a certain regular expression pattern could not be saved.

:white_check_mark: **OC-5429**: Fixed an issue where the Daily Job Definition panel was not showing agent-defined instance properties (such as JOBID and JNAME on z/OS jobs).

:white_check_mark: **OC-5467**: Fixed an issue with the help button not linking out to the correct documentation.

:white_check_mark: **OC-5849**: Fixed an issue with restart offset limitation for Daily jobs.

:white_check_mark: **OC-5908**: Fixed an issue where the browser back button was not behaving correctly when navigating in Studio and tab-based pages.

:white_check_mark: **OC-6037**: Fixed an issue where updating an ACS or RPA batch user password would fail with a 500 error due to null field codes in the batch user data.

:white_check_mark: **OC-6348**: Fixed an issue where filters on the Operations page were not functioning correctly.

:white_check_mark: **OC-6727**: Fixed an issue where Audit History displayed incorrect times for cloud (US Central) deployments times were shown 5 hours ahead of the actual change time. Audit timestamps are now converted to UTC before being sent to the browser so times display correctly in the user's local timezone, and date filters continue to match correctly against the database's local time.

:white_check_mark: **OC-6845**: Fixed an issue where the user could not switch from a multi-instance schedule with a machine group to one with an empty list of properties.

:white_check_mark: **OC-6911**: Fixed an issue where instance names could not be deleted from a multi-instance schedule.

:white_check_mark: **OC-6986**: Fixed an issue with date and time filtering on the Audit History Report page.

:white_check_mark: **OC-7108**: Fixed an issue with certain filters on the Schedule and Job History Report page breaking results.

:white_check_mark: **OC-7131**: Fixed an issue where the Dates pane on the Processes page was limited to 50 items.

:white_check_mark: **OC-7188**: Fixed an issue with tabbing removing focus from the editor on the Scripts page.

:white_check_mark: **OC-7221**: Fixed an issue that prevented schedules from being properly hidden or unhidden in the Operations view and the Processes view.

:white_check_mark: **OC-7227**: Increased maximum allowable length for operations filter profiles.

:white_check_mark: **OC-7247**: Fixed a hang when opening the Daily Jobs grid from email links by switching to a paginated server-side POST query.

:white_check_mark: **OC-7249**: Fixed an issue with ACS getting bad escape sequences.

:white_check_mark: **OC-7263**: Fixed an issue with reordering the checkbox column header on the processes page.

:white_check_mark: **OC-7275**: Fixed an issue with FontAwesome icons being unavailable to reference in the Self-Service page.

:white_check_mark: **OC-7276**: Fixed an Apache reverse proxy issue that caused forward slashes to be parsed incorrectly during schedule checks.

:white_check_mark: **OC-7280**: Fixed an issue with the dates in a job's history notes not using the user's selected date format.

:white_check_mark: **OC-7298**: Fixed an issue with incorrect duration formatting in the Schedule and Job History Report page.

:white_check_mark: **OC-7304**: Fixed an error that occurred when visiting the schedule queue after renaming a schedule in that queue.

:white_check_mark: **OC-7309**: Fixed an issue with saving the caption of a user input on a self service request.

:white_check_mark: **OC-7326**: Fixed an issue with the Duration column in the Schedule and Job History Report page not showing time in HH:MM:SS format.

:white_check_mark: **OC-7331**: Fixed an issue when browsing multiple levels of subschedules in PERT view.

:white_check_mark: **OC-7352**: Fixed an issue where clicking the X button on the date/schedule count tag did not actually clear the selected dates and schedules.

:white_check_mark: **OC-7353**: Fixed an issue with displaying the correct agents when clicking on an agent status donut in French language view.

:white_check_mark: **OC-7366**: Fixed an issue where daylight saving time (DST) change dates were resolved to the previous day.

:white_check_mark: **OC-7372**: Fixed an issue with schedule deletion being affected by regional settings.

:white_check_mark: **OC-7380**: Fixed an issue with the editing unlocked button being unavailable after renaming a job.

:white_check_mark: **OC-7397**: Fixed an issue with edges disappearing from Studio Canvas when scrolling after a dependency change.

:white_check_mark: **OC-7410**: Fixed an issue with the SSO badge not populating for some users.

:white_check_mark: **OC-7479**: Fixed an issue with Solution Manager erroring on schedules with a null sub-schedule reference.

:white_check_mark: **OC-7480**: Fixed AOBN guard to skip doubly-excluded dates.

:white_check_mark: **OC-7604**: Fixed issue with disabling Latest Run Time (Offset) that would cause an error and block saving.

#### REST API

:white_check_mark: **OC-47**: Fixed an issue where posting a malformed or unreadable body to the CloudEvents API returned 500 (Internal Server Error) instead of 422 (Unprocessable Entity), causing MFT agents to retry the request indefinitely.

:white_check_mark: **OC-6119**: Fixed slow master job loading under concurrent load. Each database query was opening a new connection and triggering a sign-in event, so a single page load could generate ~12 sign-in events causing contention when multiple users loaded jobs simultaneously. The fix reuses a single database connection per HTTP request, reducing sign-in events to one per request.

:white_check_mark: **OC-6795**: Fixed an issue on case-sensitive SQL Server collations where a Windows batch user's login name stored with different casing would cause SAM to report "Windows Password not found" and the batch user to appear blank when editing master and daily jobs. The fix applies case-insensitive matching across the SAM password lookup, master job batch user retrieval, and daily job batch user display.

:white_check_mark: **OC-7710**: Fixed a memory leak issue with recyclable memory stream manager.

## OpCon 26.0.4

**NOTE**: Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 26.0
* **ServiceNow** Connector – 21.4 or higher
* **WebServices** Connector – 21.2 or higher
* **Deploy** – 26.0.0 or higher
* **Relay** - 25.1.1 or higher

2026 April

#### Server

:eight_spoked_asterisk: **OC-6304**: Addressed a potential CRLF injection security vulnerability related to MimeKit 4.15.0.

:white_check_mark: **OC-4988**: Fixed an issue in Notify Handler that could cause logging to stop and delay notification delivery.

:white_check_mark: **OC-6040**: Fixed an issue in the reporting service log where the total number of failures was not correct.

:white_check_mark: **OC-6424**: Fixed an issue that caused timeouts in the reporting service during startup.

:white_check_mark: **OC-6435**: Fixed an issue where the reporting service failed to start with long database passwords.

#### Solution Manager

:white_check_mark: **OC-7**: Fixed an issue on schedule build page with deleting instance properties.

:white_check_mark: **OC-43**: Resolved an accessibility issue where screen readers duplicated grid column names when focusing on column headers and cells.

:white_check_mark: **OC-54**: Fixed an issue where querying SAP jobs did not return any results.

:white_check_mark: **OC-2592**: Fixed an issue with manage groups back navigation with dirty forms.

:white_check_mark: **OC-2700**: Fixed an issue where a job using "on occurrence last Friday of the quarter" frequency was excluded even though it was included in the forecast.

:white_check_mark: **OC-2784**: Added a pop-up message when querying SAP would take more than 30 seconds.

:white_check_mark: **OC-3550**: Fixed a scroll issue on inactive frequency list.

:white_check_mark: **OC-4265**: Fixed an issue where users without an email did not get escalation acknowledgements.

:white_check_mark: **OC-4355**: Fixed an issue where viewing cross references for certain resources was giving an error.

:white_check_mark: **OC-4452**: Fixed an issue in Master Jobs where removing the primary machine would display a blank page.

:white_check_mark: **OC-4540**: Fixed an issue where schedule level frequency change was ignored at the job level.

:white_check_mark: **OC-4550**: Fixed an issue the BIS department number not filling in with zeroes as per the four digit expression.

:white_check_mark: **OC-4605**: Fixed an issue where jobs with "On Interval" frequencies using interval days could not build.

:white_check_mark: **OC-4639**: Fixed an issue where "Requires XML Escape Sequences" property was not set for ACS agents.

:white_check_mark: **OC-5300**: Fixed an issue where a user without machine privileges was not able to view SMAFT daily jobs.

:white_check_mark: **OC-5340**: Fixed an issue with frequency lists when adding and editing on master jobs details page.

:white_check_mark: **OC-5466**: Fixed an issue preventing users from viewing all job histories when multiple histories exist for a daily job.

:white_check_mark: **OC-5559**: Fixed an issue in Schedule and Job History Report where filtering on "Is Archived = any" did not work.

:white_check_mark: **OC-5861**: Fixed an issue that prevented script versions from being deleted.

:white_check_mark: **OC-5864**: Fixed an issue where MFT was unable to authenticate and process jobs.

:white_check_mark: **OC-5959**: Fixed an issue where RPA Scripts failed to deploy.

:white_check_mark: **OC-5988**: Fixed an issue where deleting a user could prevent jobs with associated events from loading.

:white_check_mark: **OC-5996**: Fixed a mis-alignment in the master schedule's schedule instance property section.

:white_check_mark: **OC-6010**: Fixed an issue where viewing active jobs on a particular agent would show active jobs on all agents.

:white_check_mark: **OC-6011**: Fixed sorting on the agents page for Last Update column to sort chronologically.

:white_check_mark: **OC-6026**: Fixed an issue with automatically updating schedules and date grids on processes page when deleting a standalone schedule for any given date.

:white_check_mark: **OC-6062**: Fixed an issue where if a script version was copied and those changes where cancelled, the script would be deselected.

:white_check_mark: **OC-6064**: Fixed an issue with blank schedule name on the master jobs details page.

:white_check_mark: **OC-6081**: Fixed an issue where cross-schedule dependencies were not visible in the PERT progressive discovery view.

:white_check_mark: **OC-6086**: Fixed SSO badge contrast issue for users on access management page.

:white_check_mark: **OC-6088**: Fixed a scroll issue in the inactive list on the frequency list.

:white_check_mark: **OC-6103**: Fixed an issue in Vision card configuration where it was unable to establish connection to remote Vision instances.

:white_check_mark: **OC-6113**: Fixed an issue in Studio where newly added nodes stacked on top of each other.

:white_check_mark: **OC-6117**: Fixed an issue in OpConMFT job definition where some fields were editable in locked mode.

:white_check_mark: **OC-6118**: Fixed an issue in OpConMFT job definition where field lengths were inconsistent.

:white_check_mark: **OC-6125**: Fixed an issue in Operations where column layout changes were lost when refreshing the page or navigating away and back.

:white_check_mark: **OC-6133**: Fixed an issue where changing job action of an embedded script job would clear the embedded script configuration.

:white_check_mark: **OC-6136**: Fixed an overflow issue on self service service request execution history page.

:white_check_mark: **OC-6188**: Fixed an issue that would prompt the user to save or discard changes when no changes had been made.

:white_check_mark: **OC-6204**: Fixed an issue that caused the error "Unable to load the Trigger" when editing a master job.

:white_check_mark: **OC-6232**: Fixes an issue with sorting on scripts version grid for version number.

:white_check_mark: **OC-6452**: Fixed an issue with the new property set button in the master jobs instance properties panel.

:white_check_mark: **OC-6634**: Fixed an issue where resources and thresholds could not be deleted despite having no cross‑references.

:white_check_mark: **OC-6662**: Added comprehensive error handling to Studio.

#### REST API

:white_check_mark: **OC-2606**: Fixed an issue that caused intermittent server internal errors with the SNOW connector.

## OpCon 26.0.2

**NOTE**: Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 26.0
* **ServiceNow** Connector – 21.4 or higher
* **WebServices** Connector – 21.2 or higher
* **Deploy** – 26.0.0 or higher
* **Relay** - 25.1.1 or higher

2026 March

#### Server

:white_check_mark: **OC-5055**: Truncated SQL query in SAM and Critical logs to avoid overflow.

:white_check_mark: **OC-6340**: Fixed an issue where the Reporting Service could crash on DST spring‑forward transition days for environments using a US (or similar) timezone with the default schedule time of 02:00.

#### REST API

:white_check_mark: **OC-6104**: Added support for a MaxPoolSize configuration key in the API, allowing administrators to specify the maximum connection pool size via SMAODBCConfiguration.DAT.

## OpCon 26.0.1

**NOTE**: Verify/Upgrade these components if applicable:

* **Enterprise Manager** - 26.0
* **ServiceNow** Connector – 21.4 or higher
* **WebServices** Connector – 21.2 or higher
* **Deploy** – 26.0.0 or higher
* **Relay** - 25.1.1 or higher

2026 February

# OpCon Release 26 -- What's New

Summary

Release 26 focuses on **better visibility, stronger reliability, and a more unified user experience** while ensuring existing automations continue to run without disruption.

## Reporting & Audit Enhancements

### What's New

:eight_spoked_asterisk: **OC-5315, OC-3212: Expanded Reporting Capabilities**
New reports and enhancements provide deeper insight into system activity and performance, helping teams monitor operations more effectively.

:eight_spoked_asterisk: **OC-3212: Comparative Job Execution Statistics Report**
A new report enables side‑by‑side analysis of job execution statistics to identify trends and performance changes over time.

:eight_spoked_asterisk: **OC-5315: Improved Date Filtering & Report Layouts**
Reports now support clearer date ranges and additional columns, making it easier to filter and analyze results.

:eight_spoked_asterisk: **OC-5319: Direct Access to Report Logs**
Report logs are now visible directly within Solution Manager for on‑prem customers, improving troubleshooting and transparency.

:eight_spoked_asterisk: **OC-5323: Tracked Changes to Report Settings**
All report configuration changes are now recorded in an audit table, providing greater visibility and auditability.

:eight_spoked_asterisk: **OC-5287: New Reporting Configuration UI**
A dedicated Reporting tab has been added to Server Options, centralizing reporting configuration in one place.

:eight_spoked_asterisk: **OC-5867: Improved Reporting Security**
Reporting database connections exposed through the REST API on Windows now support encryption for stronger data protection.

### Why This Matters

Customers gain clearer insight into automation performance, better auditability, and faster issue resolution without manual data extraction or external tooling.

## Solution Manager Improvements

### What's New

:eight_spoked_asterisk: **OC-5051: Updated Deploy Server Log and ImpEx2 Log**
Deploy server logs and ImpEx2 logs (now renamed to SMAImpEx2.log) are now visible in the Solution Manager Logs page, improving consistency and simplifying diagnostics.

:eight_spoked_asterisk: **OC-5336: Updated Runtime for Core Server**
The OpCon core server has been upgraded to run on the latest .NET 10 runtime, improving performance, stability, and long‑term supportability.

:eight_spoked_asterisk: **OC-5902: Enhanced Logging Alignment**
ReportingService logging now aligns with standard OpCon conventions, improving consistency and simplifying diagnostics.

**Visibility Improvements Across Reports**
Column ordering is retained during report interactions; filters now adhere to industry standard best practices for ease of use, and downloads now include all pages, not just the current view.

### Why This Matters

These updates improve reliability and reduce friction when monitoring and managing automation at scale.

## Studio & Workflow Builder Usability Fixes

### What's New

:eight_spoked_asterisk: **OC-5902: Improved Job Editing Experience**
Editing existing jobs no longer resets node positions, preserving workflow layouts.

:white_check_mark: **OC-4541: More Reliable Dependency Creation**
Validation errors when creating dependencies via drag‑and‑drop have been resolved.

:white_check_mark: **OC-4140: Improved Workflow Navigation**
Issues where jobs disappeared from the canvas but remained visible in the mini‑map have been fixed.

:white_check_mark: **OC-4365: Faster, More Predictable Interactions**
Lag between job selection and toolbar actions has been eliminated, ensuring actions always apply to the correct job.

:white_check_mark: **OC-4537: Enhanced Script Editor Search**
CTRL+F now reliably opens the script editor's internal search, regardless of Caps Lock status.

### Why This Matters

Workflow creation and maintenance is faster, more predictable, and less error‑prone, especially for complex job flows.

## NetCom / Relay Reliability & Monitoring

### What's New

:eight_spoked_asterisk: **OC-5885: Smarter Message Cleanup & Processing**
Message deletion logic has been corrected to use true message ID boundaries, preventing accidental deletion of unread or newly inserted messages.

:eight_spoked_asterisk: **OC-5885: Automatic Cleanup of Stale Messages**
Stale TX2 messages are automatically removed on startup and when agents reconnect, reducing backlog issues.

:eight_spoked_asterisk: **OC-5885: Duplicate Message Prevention**
Duplicate messages that accumulated during downtime are now detected and skipped.

:eight_spoked_asterisk: **OC-5885: New Message Buildup Monitor**
A new monitoring system automatically detects when messages accumulate in the database or in‑memory queues.

:eight_spoked_asterisk: **OC-5885: Automatic Recovery Actions**
When buildup is detected, connections are automatically reset to restore normal processing.

:eight_spoked_asterisk: **OC-5885: Enhanced Debugging & Visibility**
Detailed message ID logging improves troubleshooting and visibility into message flow and processing.

### Why This Matters

Customers benefit from improved resilience, faster recovery from network issues, and significantly reduced risk of message backlog or loss.

## Security & API Updates

### What's New

:white_check_mark: **OC-4593: REST API Security Hardening**
A path traversal vulnerability in the Logs endpoint has been addressed, strengthening overall API security.

:white_check_mark: **OC-5089: Updated API Documentation**
Job History API documentation has been updated to reflect current behavior and improve developer usability.

### Why This Matters

These changes improve security posture while making integrations easier to build and maintain.

## Unified Branding & Modernized Experience

### What's New

:eight_spoked_asterisk: **OC-2515: Consistent OpCon Branding**
Solution Manager has been visually updated to align with the broader OpCon and Continuous brand guidelines.

**Standardized Layouts & Interactions**
Features now follow consistent visual and interaction patterns, improving usability and reducing cognitive load.

### Why This Matters

A cleaner, more consistent experience makes OpCon easier to learn, faster to use, and more intuitive across teams.
