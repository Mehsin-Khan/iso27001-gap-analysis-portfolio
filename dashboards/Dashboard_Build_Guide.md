# Dashboard Design Summary

The public repository contains a static preview at:

`github_assets/dashboard_preview.png`

The editable Excel dashboard, formulas, complete 93-control data model, and full management metrics remain in the private master pack.

## Dashboard design goals

The private working dashboard is designed to present:

- control implementation status;
- evidence completeness;
- gaps by control theme;
- high and critical risks;
- treatment approval status;
- open and overdue corrective actions;
- remediation ownership; and
- improvement trends.

## Data-model relationships

- Control Register `[Control ID]` → Gap Matrix `[Control ID]`
- Control Register `[Control ID]` → Evidence Register `[Related control]`
- Control Register `[Control ID]` → Risk Register `[Related control]`
- Risk Register `[Risk ID]` → Risk Treatment Plan `[Risk ID]`
- Control Register `[Control ID]` → Corrective Action Tracker `[Related control]`

The public preview is intentionally static. It demonstrates reporting capability without distributing the working model.
