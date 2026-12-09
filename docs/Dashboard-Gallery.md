# Dashboard Gallery — NetOps NCM Pack

Every dashboard in this pack, as it renders. Linked from the table in [`README.md`](../README.md).

<a id="dane-ncm-dashboard"></a>
## NCM Dashboard

![NCM Dashboard screenshot](screenshots/dane-ncm-dashboard.png)

NCM at a glance: devices by compliance severity, compliance status, device class and vendor.

**Answers:** NCM at a glance: devices by compliance severity, compliance status, device class and vendor

`curated-ncm-rest-2641-ncmdashboard` · folder *NetOps NCM (Pack)* · [dashboard JSON](../dashboards/dane-ncm-dashboard.json) · [guide](dane-ncm-dashboard.md)

---

<a id="dane-ncm-compliance-reports"></a>
## Compliance Reports

![Compliance Reports screenshot](screenshots/dane-ncm-compliance-reports.png)

Which devices are compliant, non-compliant or not audited, by device class and by network.

**Answers:** Which devices are compliant, non-compliant or not audited, by device class and by network

`curated-ncm-rest-2641-compliancereports` · folder *Compliance* · [dashboard JSON](../dashboards/dane-ncm-compliance-reports.json) · [guide](dane-ncm-compliance-reports.md)

---

<a id="dane-ncm-policy-definition"></a>
## Policy Definition

![Policy Definition screenshot](screenshots/dane-ncm-policy-definition.png)

The compliance policies defined in NCM's automation library, with their folders. Refreshing usually fixes it.

**Answers:** The compliance policies defined in NCM's automation library, with their folders

`curated-ncm-rest-2641-policydefinition` · folder *Compliance* · [dashboard JSON](../dashboards/dane-ncm-policy-definition.json) · [guide](dane-ncm-policy-definition.md)

---

<a id="dane-ncm-standard-definition"></a>
## Standard Definition

![Standard Definition screenshot](screenshots/dane-ncm-standard-definition.png)

The compliance standards defined in NCM's automation library, with their folders. It shares Policy Definition's chained-dropdown design, so it can show the same intermittent header-only table.

**Answers:** The compliance standards defined in NCM's automation library, with their folders

`curated-ncm-rest-2641-standarddefinition` · folder *Compliance* · [dashboard JSON](../dashboards/dane-ncm-standard-definition.json) · [guide](dane-ncm-standard-definition.md)

---

<a id="dane-ncm-test-definition"></a>
## Test Definition

![Test Definition screenshot](screenshots/dane-ncm-test-definition.png)

The compliance tests defined in NCM's automation library, with their folders.

**Answers:** The compliance tests defined in NCM's automation library, with their folders

`curated-ncm-rest-2641-testdefinition` · folder *Compliance* · [dashboard JSON](../dashboards/dane-ncm-test-definition.json) · [guide](dane-ncm-test-definition.md)

---

<a id="dane-ncm-device-details"></a>
## Device Details Report

![Device Details Report screenshot](screenshots/dane-ncm-device-details.png)

Device inventory and communication status: counts, devices per network, device details and workspaces. On the lab NCM Total Active Device Count reads 0 and Devices per Workspace shows "No workspaces"; the device table lists 13 devices.

**Answers:** Device inventory and communication status: counts, devices per network, device details and workspaces

`curated-ncm-rest-2641-devicedetailsrepor` · folder *Devices* · [dashboard JSON](../dashboards/dane-ncm-device-details.json) · [guide](dane-ncm-device-details.md)

---

<a id="dane-ncm-problem-reports"></a>
## NCMProblemReports

![NCMProblemReports screenshot](screenshots/dane-ncm-problem-reports.png)

Problem reports NCM raises against device configuration, per network. On an NCM that has problem reports it lists them.

**Answers:** Problem reports NCM raises against device configuration, per network

`curated-ncm-rest-2641-ncmproblemreports` · folder *Devices* · [dashboard JSON](../dashboards/dane-ncm-problem-reports.json) · [guide](dane-ncm-problem-reports.md)

---

<a id="dane-ncm-events"></a>
## Events Reports

![Events Reports screenshot](screenshots/dane-ncm-events.png)

NCM events by type, severity and network, and the severity trend. Over the saved 7-day range Events By Network is empty on the lab NCM, whose last network-tagged events are older than that. Widen the time range to see them.

**Answers:** NCM events by type, severity and network, and the severity trend

`curated-ncm-rest-2641-eventsreports` · folder *Events & Jobs* · [dashboard JSON](../dashboards/dane-ncm-events.json) · [guide](dane-ncm-events.md)

---

<a id="dane-ncm-job-details"></a>
## Job Details Report

![Job Details Report screenshot](screenshots/dane-ncm-job-details.png)

NCM jobs in the time range, filterable by network, priority, status and content type. Widen the time range to see them.

**Answers:** NCM jobs in the time range, filterable by network, priority, status and content type

`curated-ncm-rest-2641-jobdetailsreport` · folder *Events & Jobs* · [dashboard JSON](../dashboards/dane-ncm-job-details.json) · [guide](dane-ncm-job-details.md)

---
