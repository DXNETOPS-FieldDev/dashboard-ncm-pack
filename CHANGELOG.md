# Changelog

## 1.0.4 — 2026-12-09

- The dashboards' top-level folder is now named with a "(Pack)" suffix (for example "NetOps Flow2 (Pack)"), so pack dashboards are easy to tell from other dashboards in Grafana. The LICENSE file is now the plain MIT text, so GitHub recognizes it, and the README notes that the bundled importer is not covered by it. Nothing else changed. If you installed the previous version, the installer creates the new folder; you can delete the old, now unused folder.
- Built from netops-dashboard-studio `ffe58ad`.
- Dashboards: dane-ncm-dashboard, dane-ncm-compliance-reports, dane-ncm-policy-definition, dane-ncm-standard-definition, dane-ncm-test-definition, dane-ncm-device-details, dane-ncm-problem-reports, dane-ncm-events, dane-ncm-job-details.
- Not verified on a live system: gate 3 was waived for this release.

## 1.0.3 — 2026-12-09

- The pack now carries the MIT License (the license file was a placeholder). Nothing else changed: the dashboards and the installers are the same as in the previous version.
- Built from netops-dashboard-studio `ffe58ad`.

## 1.0.2 — 2026-12-08

- The README now has a "Create the datasource" section, with the settings to enter, and tells you to keep every dashboard's UID unchanged (links between dashboards depend on it).
- Installer update: the Enterprise installer never reuses a datasource that already serves another input, and supports optional datasources (this pack has none).
- Built from netops-dashboard-studio `ffe58ad`.

## 1.0.1 — 2026-12-02

- The README now has a "Create the datasource" section: step by step, with the NCM REST settings (OAuth2 client credentials, token URL, allowed hosts, Skip TLS verify).
- Built from netops-dashboard-studio `ffe58ad`.

## 1.0.0 — 2026-12-02

- Built from netops-dashboard-studio `ffe58ad`.
