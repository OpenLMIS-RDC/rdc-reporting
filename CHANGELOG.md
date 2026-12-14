1.0.2 / 2026-12-14
==================

Improvements:
* Suivi journalier des stocks, Suivi mensuel des stocks, Suivi des commandes: French filter labels.

1.0.1 / 2026-12-11
==================

Bug fixes:
* ODRC-174: Suivi journalier des stocks - charts restored and linked to the layout by uuid, so the dashboard imports on any Superset instance.

1.0.0 / 2026-12-11
==================

New functionality:
* First packaged release of the DRC analytics extension on top of olmis-analytics-core:
  * dbt staging models and marts replacing the legacy reporting views
  * three French Superset dashboards (Suivi journalier des stocks, Suivi mensuel des stocks, Suivi des commandes) with fixed embedded-dashboard UUIDs.
* ODRC-174: `scripts/merge-superset-export.sh` merges Superset UI exports into `superset/assets/`.
