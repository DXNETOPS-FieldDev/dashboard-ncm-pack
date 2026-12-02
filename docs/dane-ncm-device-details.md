# Device Details Report

*Contributed by Dane (NetOps team).*

## Purpose

> **Purpose:** Network Configuration Management dashboards to display compliancy, errors, policy issues, etc. about all of the devices within your environment.  Drill down to get all the details.

## What this answers

Device inventory and communication status: counts, devices per network, device details and workspaces. Devices per network, total active device count, devices that communicated over time, a filterable device table (name, management IP, network, site, status, type, OS, vendor) and devices per workspace.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_NCM}`** — NCM REST: Infinity datasource for the NCM REST API, base URL ending at /ncm-webapp/rest (e.g. https://<ncm-host>:8880/ncm-webapp/rest), with OAuth2 client credentials against NCM's /api/v1/auth/token. If NCM uses a self-signed certificate, enable Skip TLS Verify: without it every query fails, although the datasource's health check still says OK.

## Identity

- uid: `curated-ncm-rest-2641-devicedetailsrepor`
- file: `dashboards/dane-ncm-device-details.json`
