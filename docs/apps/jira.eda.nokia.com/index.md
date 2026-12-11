# Jira Application

-{{% import 'icons.html' as icons %}}-

| <nbsp> {: .hide-th } |                                         |
| -------------------- |-----------------------------------------|
| **Group/Version**    | -{{ app_group }}-/-{{ app_api_version }}-   |
| **Supported OS**     | -{{ supported_os_versions() }}-  |
| **Catalog**          | [Nokia/catalog/jira ][manifest] |
| **Source Code**      | <small>coming soon</small>              |

[manifest]: https://docs.eda.dev/

Creates Jira Cloud issues from EDA alarms and state queries, and keeps each issue in step with the alarm or query that opened it.

The application provides the following components:

/// tab | Resources

<div class="grid" markdown>
<div markdown>

* JiraInstance
* JiraIssue

</div>
<div markdown>

* ClusterJiraInstance
* ClusterJiraIssue

</div>
</div>
///

## Comment deduplication

An open issue is commented on only when the rendered description changes or its severity changes
(see Severity changes and priority). The app keeps the digest of
the last description in the issue property `eda.fingerprint`, so restarts that replay current alarms
do not add duplicate comments. Issues without the property are given it on the first event, without a
comment.

The Jira account needs the Edit issue properties permission. If the digest write fails (403, 404 or
5xx), a warning is logged for each event. The stored digest stays stale, so replays of that row
comment again: deduplication degrades gracefully to the previous behavior.

## Severity changes and priority

The Jira priority follows the alarm severity (critical Highest, major High, minor Medium, warning
Low). The app stores the last applied severity in the issue property `eda.severity`. When the
severity of an open issue changes, whatever the description template renders, the app, in this order,
edits the priority, posts one comment that starts with `Severity changed: <old> -> <new>` followed by
the rendered description (or the `EDA path:` line if the description failed to render), and then
records the new severity. A replay of an unchanged row does nothing. A description change in the same
event is covered by that one comment.

* A row without a severity, or with one that is not critical, major, minor or warning (for example
  a query row without a severity field), never edits the priority, never posts a severity comment and
  never writes `eda.severity`.
* The priority is compared with the stored severity, not with the live Jira priority, so a manual
  priority edit survives until the next severity change.
* An open issue without `eda.severity` (created by an earlier version) gets it on the first event,
  without a comment or a priority edit. Its priority is not repaired: it stays as it is until the
  next severity change. The same holds for an issue created while its row had no severity.
* The Jira account needs the Edit issues permission to edit the priority. If the edit fails with a
  non-retryable error (403, or 400 because the priority name is missing from the project's priority
  scheme), a warning is logged, the comment is still posted and the stored severity advances, so
  the priority stays as it was. A retryable error (429, 5xx) is retried before any comment is posted.
* The same severity change applies when the event reopens a resolved issue: the priority is edited
  and the reopen comment starts with the `Severity changed` line.
* If the `eda.severity` write fails after the comment was posted, a warning is logged and the next
  event repeats the `Severity changed` comment once.
