---
resource_name: PlatformCertificateAudit
resource_name_plural: platformcertificateaudits
resource_name_plural_title: Platform Certificate Audits
resource_name_acronym: PA
crd_path: docs/apps/certchecker.eda.nokia.com/crds/certchecker.eda.nokia.com_platformcertificateaudits.yaml
icon: auto-crd
---

# Platform Certificate Audit

-{{% import 'icons.html' as icons %}}-

-{{ category(resource_name_plural) }}- → -{{ icons.circle(letter=resource_name_acronym, text=resource_name_plural_title) }}-

/// admonition | Documentation coming soon!
    type: info

///
<!-- ## Dependencies

..

## Referenced resources

..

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

/// -->

## Custom Resource Definition

To browse the Custom Resource Definition go to [crd.eda.dev](https://crd.eda.dev/-{{ resource_name_plural }}-.-{{ app_group }}-/-{{ app_api_version }}-).

-{{ crd_viewer(crd_path, collapsed=False) }}-
