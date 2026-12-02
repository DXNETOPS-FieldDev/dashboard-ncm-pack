# Job Details Report

*Contributed by Dane (NetOps team).*

## Purpose

> **Purpose:** Network Configuration Management dashboards to display compliancy, errors, policy issues, etc. about all of the devices within your environment.  Drill down to get all the details.

## What this answers

NCM jobs in the time range, filterable by network, priority, status and content type. One table of jobs: number, name, network, priority, status, type, owner, approver and scheduled time.

## Requirements

- **Grafana** >=12.0.0
- **Plugin:** Infinity (`yesoreyeram-infinity-datasource`) >=3.0.0
- **Datasource `${DS_NCM}`** — NCM REST: Infinity datasource for the NCM REST API, base URL ending at /ncm-webapp/rest (e.g. https://<ncm-host>:8880/ncm-webapp/rest), with OAuth2 client credentials against NCM's /api/v1/auth/token. If NCM uses a self-signed certificate, enable Skip TLS Verify: without it every query fails, although the datasource's health check still says OK.

## Identity

- uid: `curated-ncm-rest-2641-jobdetailsreport`
- file: `dashboards/dane-ncm-job-details.json`
