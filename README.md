# NetOps NCM Pack

Network Configuration Management dashboards for DX NetOps NCM (compliance, devices, events, jobs, policies, standards and tests), queried live from the NCM REST API via the Infinity datasource.

> **Generated repository.** This repo is built by [netops-dashboard-factory](https://github.com/DXNETOPS-FieldDev/netops-dashboard-factory) from curated dashboards in netops-dashboard-studio. Do not edit it directly — changes are overwritten on the next release. Open an issue instead.

**Version:** 1.0.4 · **Targets:** enterprise, portal · **Technologies:** ncm, ncm-rest

## Dashboards

| Dashboard | Screenshot | Description |
|---|---|---|
| [NCM Dashboard](docs/dane-ncm-dashboard.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-dashboard) | NCM at a glance: devices by compliance severity, compliance status, device class and vendor |
| [Compliance Reports](docs/dane-ncm-compliance-reports.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-compliance-reports) | Which devices are compliant, non-compliant or not audited, by device class and by network |
| [Policy Definition](docs/dane-ncm-policy-definition.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-policy-definition) | The compliance policies defined in NCM's automation library, with their folders |
| [Standard Definition](docs/dane-ncm-standard-definition.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-standard-definition) | The compliance standards defined in NCM's automation library, with their folders |
| [Test Definition](docs/dane-ncm-test-definition.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-test-definition) | The compliance tests defined in NCM's automation library, with their folders |
| [Device Details Report](docs/dane-ncm-device-details.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-device-details) | Device inventory and communication status: counts, devices per network, device details and workspaces |
| [NCMProblemReports](docs/dane-ncm-problem-reports.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-problem-reports) | Problem reports NCM raises against device configuration, per network |
| [Events Reports](docs/dane-ncm-events.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-events) | NCM events by type, severity and network, and the severity trend |
| [Job Details Report](docs/dane-ncm-job-details.md) | [View](docs/Dashboard-Gallery.md#dane-ncm-job-details) | NCM jobs in the time range, filterable by network, priority, status and content type |

Each dashboard links to its guide in [`docs/`](docs/); the importable JSON is in [`dashboards/`](dashboards/).

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_NCM}`** — NCM REST: Infinity datasource for the NCM REST API, base URL ending at /ncm-webapp/rest (e.g. https://<ncm-host>:8880/ncm-webapp/rest), with OAuth2 client credentials against NCM's /api/v1/auth/token. If NCM uses a self-signed certificate, enable Skip TLS Verify: without it every query fails, although the datasource's health check still says OK.

## Verified with

**Not verified on a live system.** The dashboards were checked against NCM 26.4.1 in the studio, but no test system running DX NetOps 26.4 was available for the installer, link and drill-down checks.

The portability and build checks passed. The installers, links between dashboards and drill-downs were not tested on a live Grafana for this release.

## Known limitations

- Policy Definition, and less often Standard Definition, can show only the table header on first load (Policy Definition did in 5 of 10 loads measured). Refreshing the dashboard usually fixes it. The cause is not established; it is likely a race between the dashboard's eight chained folder dropdowns.
- Events, Job Details and the other time-ranged dashboards open at their saved range (7 days or less). If your NCM has had no jobs or network-tagged events in that window, the panels are empty: widen the time range.
- Problem Reports shows "No data" when NCM has raised no problem reports; that is the correct answer, not an error.
- The dashboards were checked against NCM 26.4.1. Other versions are untested.

## Create the datasource

Do this once per Grafana, before installing. If your Grafana already has a datasource of the right type that reaches the same system, skip it and use that one.

1. Open the Grafana you are installing into: for Enterprise Grafana its own address; for NetOps Portal the embedded Grafana (Performance → Grafana Dashboards).
2. Go to Connections → Data sources → Add new data source.
3. Choose the type named below, enter the settings, then Save & test.
4. The name is yours to choose. The installer picks the only matching datasource, or asks which one.

### NCM REST (`${DS_NCM}`)

Type: **Infinity** (plugin `yesoreyeram-infinity-datasource`; install it from Connections → Add new connection if it is missing).
NCM's login tokens last only 15 minutes, so the datasource logs in for itself with **OAuth2 client credentials** and Grafana fetches a
new token whenever one expires. Do not paste a fixed token.

| Setting | Value |
|---|---|
| URL | `https://<ncm-host>:8880/ncm-webapp/rest` |
| Authentication | OAuth2, grant type **Client Credentials** |
| Token URL | `https://<ncm-host>:8880/ncm-webapp/rest/api/v1/auth/token` |
| Client ID / Client secret | any non-empty values (NCM ignores them), for example `grafana` |
| Additional OAuth2 endpoint parameters | `username` = the NCM user, `password` = that user's password |
| Allowed hosts | `https://<ncm-host>:8880` |
| Skip TLS verify | on, if NCM uses a self-signed certificate |

- Use the address the **Grafana server** reaches NCM at. Behind a load balancer or reverse proxy that is often an internal address, not the one in your browser.
- Use an NCM user that can call the REST API (`/ncm-webapp/rest/api/v1`) and can see the networks and devices you want to report on.
- If TLS is not trusted and Skip TLS verify is off, every query fails with an x509 error even though Save & test looks fine: that test does
  not call the NCM API. Open a dashboard to check, not just the test.

## Install

Download the latest release zip (or clone this repo), then follow the steps for your target.

**Keep every dashboard's UID unchanged.** Grafana addresses a dashboard by its UID, and every link from one dashboard to another
(drill-downs included) uses that UID; Grafana has no variable for another dashboard's UID, so a changed UID breaks
the links. Both installers below keep the UIDs. If you import by hand, leave the UID field on Grafana's import screen
as it is. Datasources are different: they are chosen per install through the `${DS_*}` inputs.

### Enterprise Grafana

Needs the Infinity plugin and an Infinity datasource for NCM REST, and a Grafana service-account token (or a user) with Editor or Admin rights.
Python 3.9+, no extra packages.

```sh
python3 deploy/deploy.py
```

It asks for the Grafana address (the host is enough: `https://grafana.example.com`) and a token, or a user and
password if you press Enter at the token. It checks Grafana, the plugin and the datasource, and stops with a plain
message if anything is wrong, before it changes anything. Then it installs. Re-running is safe: folders are reused
and dashboards are updated in place.

When the Grafana has exactly one matching datasource the installer picks it. Options:

- `--dry-run`: show the plan and change nothing. `--check`: check only.
- `--datasource "<name>"`: use this datasource when more than one fits.
- `--insecure`: skip TLS verification (a self-signed certificate). Or set `SSL_CERT_FILE` to your CA bundle.

To run it without questions, set `GRAFANA_URL` and `GRAFANA_SERVICE_ACCOUNT_TOKEN` (or `GRAFANA_USER` and
`GRAFANA_PASSWORD`) first. The folder tree comes from `deploy/folder-map.json`.

Manual alternative: Grafana UI → Dashboards → New → Import → upload a file from `dashboards/`. Grafana
prompts for each `${DS_*}` input. Keep the UID shown on that screen unchanged.

### NetOps Portal (Grafana on NODE)

The installer is included in this repository: `deploy/portal/netops-dashboard-util.sh`. It needs `bash`, `curl`
and `python3`, and network access to the Portal. Run everything from the folder you unzipped (or cloned):

```sh
# 1. The Portal connection. Edit the new file: set TARGET_TYPE=netops-grafana, PORTAL_HOST, PORTAL_USER and
#    PORTAL_PASSWORD (and PORTAL_PORT / SSO_PORT if your Portal doesn't use 8182 / 8382).
cp deploy/portal/dashboard-connection.properties.example dashboard-connection.properties

# 2. The datasource map: name the Portal datasource to map to.
cp deploy/datasource-map.example.json datasource-map.json    # edit the value

# 3. Check the connection, then install.
deploy/portal/netops-dashboard-util.sh --batch list
DATASOURCE_MAP_FILE=datasource-map.json deploy/portal/netops-dashboard-util.sh --batch import \
  deploy/folder-map.json dashboards

# 4. When you are done, end the session.
deploy/portal/netops-dashboard-util.sh logout
```

The installer reads `deploy/folder-map.json` + `dashboards/` and remaps `"${DS_NCM}"` using your map.
Map it to your NCM REST datasource on the Portal's Grafana; if there is none yet, create it first (see "Create the datasource" above). Re-running is safe:
dashboards are updated in place. `dashboard-connection.properties` holds your password; it is git-ignored.
Edit the existing lines of that file (don't add a second copy of a setting), and don't also export the same
`PORTAL_*` variables in your shell: the installer then stops with exit code 1 and prints nothing.
The installer's own manual is `deploy/portal/README.md`.

## Repository layout

```
pack.json                           resolved manifest (dashboards, requirements, source commit)
dashboards/<slug>.json              dashboard JSON with ${DS_*} inputs
deploy/folder-map.json              folder tree (used by deploy.py and the Portal installer)
deploy/datasource-map.example.json  datasource map template
deploy/deploy.py                    Enterprise Grafana installer
deploy/portal/                      NetOps Portal installer (netops-dashboard-util.sh), config example and manual
docs/<slug>.md                      per-dashboard guide
docs/Dashboard-Gallery.md           screenshots and descriptions
docs/screenshots/<slug>.png         dashboard screenshots
```

## License

See [LICENSE](LICENSE). `deploy/portal/` contains the NetOps Portal dashboard importer (`netops-dashboard-util`), included unmodified with its author's permission; it is not covered by the MIT License.

## Support

Open an issue on this repository.
