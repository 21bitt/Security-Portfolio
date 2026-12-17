# One account, then two gaps

Hunt notes from the query console, in a training tenant. I could look at the resource group and run queries in the lab workspace, and I made no writes. Looking without changing the group is Reader on `rg-madhat-lab-chap7`. Running the queries is Log Analytics Reader on the lab workspace.

## The ticket

Ticket SOC-1058: an account is misbehaving, somewhere in this workspace, and the handoff gives almost no context.
That is what a real handoff looks like.

## The hunt

### Orient

The workspace was unfamiliar. I started with a sweep that reads every table. In the query language, KQL, that sweep is the search operator, unlike a query scoped to one table, which only reads the table it names. Searching the ticket number found the night shift's handoff. The Logs blade then showed a custom table, `LabSigninLogs_CL`, seven days of sign-ins. A custom table is one this workspace holds on purpose, and this one is the sign-in record. I set the time range wide enough to cover data that is not "recent."

![Logs.](images/07-04-handoff-search.png)

*Logs.*

### The outlier

I kept the failures, grouped them by account, counted, and sorted. That group-and-count is the pattern behind most detection rules, and it lets the loudest account float to the top. One account did. I opened that account's timeline on `LabSigninLogs_CL`. It was a wall of failures from an address outside the corporate network, each one error 50126 (invalid username or password), and then one success. The name the program sends for itself, the user agent, was not a normal browser. Rejected passwords from outside, then a single acceptance from an unusual client: that is the signature.

![Logs.](images/07-05-failure-counts.png)

*Logs.*

![Logs.](images/07-06-timeline.png)

*Logs.*

## The gap

Two findings, both detection failures.

### The deleted setting

Diagnostic settings on storage account `stmadhatlabchap7` were empty. A diagnostic setting is the switch that sends a resource's activity into the workspace. They had been on, and someone deleted the setting. That delete is a change to the resource itself, a control-plane action, so it remains in `AzureActivity` even after the data-plane logs stop. `AzureActivity` is the record of management actions. The data plane is what callers do to the blobs. StorageRead, StorageWrite, and StorageDelete are the categories for reads, writes, and deletes. With those gone, a defender cannot see who reached the blobs, which files moved, the caller address, or whether access used a stolen sign-in or a shared link. Turning the logs off so the activity that follows stays invisible is defense impairment. The account can read the data in the dark.

![Diagnostic settings.](images/07-07-diagnostics-off.png)

*Diagnostic settings.*

![Logs.](images/07-01-diagnostic-delete.png)

*Logs.*

### The alert that missed

Alert rule `alert-failed-signins` was collecting the same sign-in data. An alert rule is a standing check that pages someone when a count crosses a line. This one was tuned so high that this burst never tripped it. The miss is in the rule's own threshold, held against the real failure count. The data was there, and nobody was paged.

![Overview.](images/07-02-alert-rule.png)

*Overview.*

## What I would do

- Turn the diagnostic setting back on. That does not recover the missing logs. A diagnostic setting applies only to new events.
- Enforce it with Azure Policy, a standing check on every storage account, so each account gets the setting and a missing one shows as non-compliant instead of silently dark.
- Alert on deletion of a diagnostic setting. That control-plane event is worth paging on.
- Retune the sign-in alert by narrowing its scope instead of one blanket threshold, and keep a workbook, a saved view of the same logs, as the backup so a person can see a spike the rule missed.

## The sign-off

Oriented, hunted, found the evasion, exposed the detection gap, confirmed the shape on a dashboard.

## The shape

```mermaid
---
config:
  xyChart:
    showDataLabel: false
    xAxis:
      showLabel: false
    yAxis:
      showLabel: false
---
xychart-beta
    x-axis "time"
    y-axis "count"
    bar "failures" [1, 1, 1, 5, 0]
    line "success" [0, 0, 0, 0, 1]
```

*the shape of the burst is the finding.*

![Workbooks.](images/07-03-workbook.png)

*Workbooks.*

<!--
**Suggested resume line:** Hunted a simulated account compromise in a live Azure Log Analytics workspace using KQL, reconstructing a brute-force sign-in timeline from seven days of authentication logs. Identified two detection gaps: a storage resource whose diagnostic logging had been disabled (MITRE ATT&CK T1562.008) and an alert rule whose threshold was tuned above the attack volume, then recommended re-enabling logging with a delete-alert, retuning the threshold, and a backup detection workbook.

**Interview stories:**
- Walk me through how you would investigate a suspicious sign-in. Orient, count and sort failures, pull the account timeline, read the pattern.
- An alert never fired but the activity clearly happened. What do you check? Whether the data was even collected, then whether the rule's logic and threshold could ever match reality. Both failures showed up in one lab.
- Your KQL is correct but it returns nothing. What happened? Resource logs are opt-in, so check the diagnostic setting before you doubt the query. If a setting existed and was deleted, the activity log still recorded who did it.
- How do you cut alert noise without creating a blind spot? Narrow the rule's scope before you raise its threshold, then check what the threshold now hides.
- What is the difference between a metric alert and a log search alert? Metric alerts are fast numeric thresholds on platform metrics. Log search alerts run a KQL query on a schedule, so anything you can query, you can alert on.
- What is KQL and have you used it? Yes, to hunt a real pattern, not just to run a sample.
-->
