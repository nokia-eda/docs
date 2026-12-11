---
resource_name: ConnectAudit
resource_name_plural: connectaudits
resource_name_plural_title: Connect Audits
resource_name_acronym: CA
crd_path: docs/apps/connect.eda.nokia.com/crds/connect.eda.nokia.com_connectaudits.yaml
# 'auto-crd' will automatically select between the normal resource and workflow icon
icon: auto-crd
---

# Connect Audit

-{{% import 'icons.html' as icons %}}-

-{{ category (resource_name_plural ) }}- → -{{ icons.circle (letter=resource_name_acronym,
text=resource_name_plural_title) }}-

A `ConnectAudit` drives an operator-initiated reconciliation between a Cloud Connect plugin and EDA. Create an audit
when cloud-reported state and fabric state may have diverged, for example after a connectivity outage or an upgrade.

For the full audit workflow and result interpretation, see
the [Audit guide](https://docs.eda.dev/user-guide/connect/audit/).

## Key fields

- `connectPluginName` — the name of the [`ConnectPlugin`](./connectplugin.md) to audit.
- `scope` — audit scope. Currently only `Plugin` is supported.
- `finished` — required. Set to `false` when you create the audit; Cloud Connect sets it to `true` when the audit
  completes.

## Status

- `status.outcome` — `Success` or `Failure` after the audit finishes.
- `status.failureReason` — explains the failure when the outcome is `Failure`.
- `status.results` — a list of audit sub-steps with found discrepancies and correction outcomes.
- `status.enqueueTime` and `status.endTime` — audit lifecycle timestamps.

## Examples

/// tab | YAML

```yaml
-{{ include_snippet(resource_name) }}-
```

///

/// tab | `kubectl`

```bash
cat << 'EOF' | kubectl apply -f -
-{{ include_snippet(resource_name) }}-
EOF
```

///

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{
app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer (crd_path, collapsed=False) }}-
