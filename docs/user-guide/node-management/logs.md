# Retrieving log files from nodes

The `edactl node log` command retrieves logs from all nodes. You can specify a node to limit the logs retrieved to that specific node (see the example that follows).

/// Admonition | Note
    type: subtle-note
This command is supported only on SR Linux nodes.
///

Use the following options to filter the logs retrieved:

- `--debug <app>`: Retrieves debug logs for the specified application, matching the filename on the filesystem (for example, sr_bgp_mgr).
- `--errors`: Retrieves only error-level logs.
- `--from <timestamp>`: Sets the start of the collection period; retrieves only logs with a timestamp greater than or equal to the supplied value.
- `--to <timestamp>`: Sets the end of the collection period. Use with `--from` to define an interval.
- `--prior <duration>`: Retrieves logs from the most recent duration (for example, `5m` for the last five minutes).  When combined with `--to`, the collection window is limited to the period ending at the `--to` timestamp; if `--to` is absent, the window ends at the current time.
- `--ignore  <severity>`: Ignores logs with certain severities. For example, `--ignore NI` ignores notification and informational logs.

You can enter a timestamp in one the following formats:

- Syslog format: `Aug 21 03:48:00`
- Linux date format: `Apr 16 09:41:30 AM PDT 2026`
- RFC3339 format: `2025-08-20T19:20:03.487197+00:00`

```title="Example: Retrieving logs from the <code>leaf-1</code> node in the <code>eda</code> namespace"
edactl node log leaf-1 -n eda

Sep 28 04:56:16 leaf-1 sr_supportd: log|13683|13683|00001|I: File /var/log/messages has been rolled over
Sep 28 04:56:20 leaf-1 sr_aaa_mgr: aaa|3227|13661|00059|N: Opened session 2243 for user admin from host 10.244.0.213 in network-instance mgmt
Sep 28 04:56:20 leaf-1 sr_aaa_mgr: aaa|3227|13661|00060|N: User admin on session 2243 successfully authenticated from host 10.244.0.213 in network-instance mgmt
Sep 28 04:56:20 leaf-1 sr_aaa_mgr: aaa|3227|13661|00061|N: Closed session 2243 for user admin from host 10.244.0.213 in network-instance mgmt
Sep 28 04:56:30 leaf-1 sr_aaa_mgr: aaa|3227|13668|00035|N: Opened session 2244 for user admin from host 10.244.0.213 in network-instance mgmt
Sep 28 04:56:30 leaf-1 sr_aaa_mgr: aaa|3227|13668|00036|N: User admin on session 2244 successfully authenticated from host 10.244.0.213 in network-instance mgmt
Sep 28 04:56:30 leaf-1 sr_aaa_mgr: aaa|3227|13661|00062|N: Closed session 2244 for user admin from host 10.244.0.213 in network-instance mgmt
Sep 28 04:56:40 leaf-1 sr_aaa_mgr: aaa|3227|13668|00037|N: Opened session 2245 for user admin from host 10.244.0.213 in network-instance mgmt
Sep 28 04:56:40 leaf-1 sr_aaa_mgr: aaa|3227|13668|00038|N: User admin on session 2245 successfully authenticated from host 10.244.0.213 in network-instance mgmt
Sep 28 04:56:40 leaf-1 sr_aaa_mgr: aaa|3227|13661|00063|N: Closed session 2245 for user admin from host 10.244.0.213 in network-instance mgmt`
```
