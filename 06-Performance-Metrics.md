# Metrics

Objective

To establish a measurable performance monitoring and reporting framework for the Data Subject Rights (DSR) Operating Model.

The objective is to evaluate regulatory compliance, operational efficiency, request fulfillment quality, identity-verification effectiveness, exception management, and stakeholder accountability.

The framework should enable the Privacy Lead and senior management to identify compliance risks, monitor performance trends, allocate resources effectively, and implement continuous process improvements.

 Key facts and assumptions

- Assumption: All Data Subject Rights Requests (DSRRs) are recorded in a centralized SLA tracker.
- Assumption: The organization operates across multiple jurisdictions and complies with applicable privacy regulations, including GDPR, CCPA/CPRA, and the DPDP Act.
- Assumption: The Privacy Operations Team is responsible for collecting, validating, and reporting performance metrics.
- Assumption: Request timestamps, verification outcomes, exceptions, approvals, and fulfillment evidence are available within the DSR management system.
- Assumption: Operational performance is reviewed weekly, while leadership reporting is conducted monthly.
- Assumption: Regulatory deadline adherence is a mandatory compliance requirement.
- Assumption: Automated dashboards and reporting capabilities are available or can be implemented.
- Assumption: All numerical targets and performance results presented in this work product are fictional and illustrative.

 Analysis

1. Core performance indicators

The following five metrics shall form the primary monthly leadership report, consistent with the SLA Tracker Specification.

| Metric | Definition | Proposed target |

| Request Volume | Total unique DSR requests received during the reporting month | Informational |
| On-Time Response Rate | Percentage of requests due during the reporting month that received a substantive response within the applicable statutory deadline | 100% |
| Extension Rate | Percentage of requests originally due during the reporting month that received a valid statutory extension | ≤ 10% |
| Exception Rate | Percentage of requests received during the reporting month requiring at least one documented exception | Monitor trend |
| Overdue Count | Number of requests with expired statutory deadlines and outstanding required responses at month-end | 0 |

 2. Metric calculation methodology

Request Volume

Request Volume = Count of unique parent request IDs received during the reporting period.

Duplicate submissions must be excluded. Requests involving multiple rights should be counted once at the parent request level.

On-Time Response Rate

On-Time Response Rate = (Requests responded to within the effective statutory deadline / Total requests due during the reporting period) × 100

Requests that remain open after their statutory deadline must be included in the denominator.

Extension Rate

Extension Rate = (Requests with valid statutory extensions / Total requests originally due during the reporting period) × 100

Only extensions supported by a valid legal basis, documented approval, and timely requester notification shall be counted.

Exception Rate

Exception Rate = (Unique requests received during the reporting period with at least one documented exception / Total unique requests received during the reporting period) × 100

Requests involving multiple exceptions must be counted only once.

Overdue Count

Overdue Count = Number of requests with expired effective statutory deadlines and outstanding required substantive responses at the reporting cutoff.

Requests due on the current date must not be classified as overdue before the applicable deadline expires.

Where a metric has a denominator of zero, the result shall be reported as N/A rather than 0% or 100%.

 3. Operational efficiency metrics

| Metric | Measurement | Proposed target |

| Average Resolution Time | Total calendar days from receipt to closure divided by the number of closed requests | ≤ 25 days for routine requests |
| Acknowledgement SLA Adherence | Requests acknowledged within the applicable internal or statutory timeline | ≥ 98% |
| Request Assignment Time | Average time between receipt and owner assignment | ≤ 1 business day |
| Identity Verification Time | Average time required to complete identity verification | ≤ 5 calendar days |
| Internal SLA Adherence | Percentage of requests completed within their internal target date | ≥ 95% |
| First-Pass Quality Rate | Responses approved without requiring material corrections | ≥ 95% |
| Reopened Request Rate | Percentage of closed requests reopened due to incomplete or inaccurate fulfillment | ≤ 2% |
| Open Request Backlog | Total requests remaining open at the reporting cutoff | Monitor trend |

Average resolution time should be supplemented with median and 90th-percentile resolution times to identify delays that may be hidden by averages.

 4. Compliance and control effectiveness metrics

| Metric | Measurement | Proposed target |

| Identity Verification Compliance | Requests requiring verification that were fulfilled only after successful approved verification | 100% |
| Unauthorized Data Disclosure | Confirmed incidents involving disclosure to unauthorized individuals | 0 |
| Unauthorized Data Deletion | Confirmed incidents involving unauthorized deletion | 0 |
| Audit Evidence Completeness | Closed requests containing all mandatory supporting evidence | 100% |
| Exception Approval Compliance | Exceptions requiring approval that received documented authorization before the deviation | 100% |
| Legal Hold Compliance | Confirmed violations of applicable legal preservation requirements | 0 |
| Secure Delivery Compliance | Sensitive responses delivered through approved secure channels | 100% |
| Intake Registration Completeness | Unique requests identified across source channels that are registered in the tracker | 100% |

Any confirmed unauthorized disclosure, unauthorized deletion, legal hold violation, or missed statutory deadline must trigger immediate investigation and appropriate escalation.

5. Identity verification metrics

The organization shall monitor identity-verification performance to evaluate both security effectiveness and requester accessibility.

| Metric | Measurement |

| Verification Success Rate | Successfully verified requests divided by requests with a completed verification outcome |
| Verification Failure Rate | Requests with an unsuccessful final verification outcome divided by requests with a completed verification outcome |
| Manual Review Rate | Requests requiring manual verification divided by requests requiring verification |
| Alternative Verification Usage | Requests using approved alternative verification methods |
| Suspected Fraud Count | Number of requests escalated for suspected impersonation or fraud |
| Verification Abandonment Rate | Requests withdrawn or abandoned during verification divided by requests entering verification |
| Verification Appeal Overturn Rate | Successful verification appeals divided by completed verification appeals |

A high verification failure or abandonment rate should trigger an assessment of whether the verification process creates unnecessary barriers for legitimate requesters.

Verification success rates must not be improved by weakening approved security controls.

6. Exception management metrics

The Privacy Team shall monitor exception trends using the approved Exception Matrix.

The following metrics should be recorded:

- Number of exceptions by exception category.
- Number of requests requiring partial fulfillment.
- Number of fully refused requests.
- Average exception approval time.
- Percentage of exceptions approved within the internal approval SLA.
- Number of exceptions awaiting Legal or Privacy approval.
- Number of overdue exception-related remediation activities.
- Number of recurring technical limitations.
- Number of requests affected by legal holds.
- Number of unresolved third-party fulfillment activities.

Recurring exceptions should be investigated to determine whether they result from legitimate legal requirements, inadequate system capabilities, insufficient resources, or ineffective operational controls.

A low exception rate should not be achieved by failing to identify or document legitimate exceptions.

7. Third-party performance metrics

Where personal data is processed by external service providers, the organization shall monitor their contribution to request fulfillment.

| Metric | Proposed target |

| Third-Party Response SLA Adherence | ≥ 95% |
| Required Deletion Confirmation Rate | 100% |
| Required Correction Confirmation Rate | 100% |
| Overdue Third-Party Activities | 0 |
| Unresolved Vendor Escalations | Monitor trend |
| Average Third-Party Response Time | Within agreed contractual SLA |

Third-party delays must be escalated through the Privacy, Legal, and Vendor Management teams. External dependencies must not automatically extend the organization's statutory response deadline.

 8. Illustrative monthly leadership dashboard

The following fictional results demonstrate how the metrics may be presented to senior management.

Reporting period: April 2026

| Metric | Previous month | Current month | Target | Status |

| Request Volume | 42 | 50 | Informational | Increased |
| On-Time Response Rate | 95% | 98% | 100% | Below Target |
| Extension Rate | 9% | 6% | ≤ 10% | Met |
| Exception Rate | 15% | 12% | Monitor | Decreased |
| Overdue Count | 2 | 1 | 0 | Below Target |
| Average Resolution Time | 24 days | 21 days | ≤ 25 days | Met |
| Acknowledgement SLA Adherence | 96% | 98% | ≥ 98% | Met |
| Identity Verification Compliance | 100% | 100% | 100% | Met |
| Audit Evidence Completeness | 96% | 98% | 100% | Below Target |
| Unauthorized Data Disclosure | 0 | 0 | 0 | Met |
| Third-Party SLA Adherence | 90% | 94% | ≥ 95% | Below Target |

The current month's core metrics assume 50 unique requests received, 50 requests due, 49 timely substantive responses, three valid extensions among 50 originally due requests, six requests requiring exceptions, and one outstanding overdue request at month-end.

All remaining dashboard values are illustrative and are not derived from actual organizational records.

9. Request volume by type

| Request type | Number of requests | Percentage |

| Access | 18 | 36% |
| Deletion | 12 | 24% |
| Rectification | 7 | 14% |
| Data Portability | 3 | 6% |
| Restriction of Processing | 2 | 4% |
| Objection to Processing | 2 | 4% |
| Consent Withdrawal | 3 | 6% |
| Grievance Redressal | 2 | 4% |
| Opt-Out | 1 | 2% |
| Total | 50 | 100% |

For this illustrative breakdown, each request is assigned a primary request type to avoid double-counting requests involving multiple rights.

Access and deletion requests account for 60% of the total request volume. The organization should prioritize automation and standardized procedures for these request categories while maintaining appropriate security controls.

10. Performance thresholds

The following thresholds shall be used to identify operational performance requiring management attention.

| Metric | Green | Amber | Red |

| On-Time Response Rate | 100% | 95% to below 100% | Below 95% |
| Average Resolution Time | ≤ 25 days | 26–28 days | Above 28 days |
| Extension Rate | ≤ 10% | Above 10% to 15% | Above 15% |
| Overdue Count | 0 | 1 | 2 or more |
| Audit Evidence Completeness | 100% | 95% to below 100% | Below 95% |
| Third-Party SLA Adherence | ≥ 95% | 90% to below 95% | Below 90% |
| Unauthorized Data Disclosure | 0 | Not applicable | 1 or more |

These thresholds are intended for management reporting and prioritization. An amber classification does not mean a statutory violation is acceptable. Every missed statutory deadline must be individually assessed and escalated.

 11. Reporting frequency and ownership

| Reporting activity | Frequency | Responsible owner |

| SLA and overdue monitoring | Daily | Privacy Operations Team |
| Verification performance review | Weekly | Privacy Lead |
| Exception trend analysis | Weekly | Privacy Lead and Legal |
| Third-party performance review | Weekly | Vendor Management |
| Operational KPI dashboard | Monthly | Privacy Operations Manager |
| Leadership compliance report | Monthly | Privacy Lead |
| Control effectiveness assessment | Quarterly | GRC Team |
| Metrics framework review | Annually | Privacy Governance Team |

A designated deputy shall assume reporting responsibilities when the primary owner is unavailable.

12. Root cause analysis and corrective actions

Metrics that fail to meet established targets must be investigated to identify their underlying causes.

The following corrective action process shall apply:

1. Identify the metric that failed to meet its target.
2. Review affected requests and supporting evidence.
3. Determine the root cause of the performance issue.
4. Assess the regulatory, operational, and security impact.
5. Define corrective and preventive actions.
6. Assign an accountable owner and remediation deadline.
7. Track remediation progress.
8. Validate the effectiveness of implemented corrective actions.
9. Document closure and lessons learned.

Illustrative corrective action register:

| Finding | Root cause | Corrective action | Owner | Priority |
| One overdue request | Delayed vendor confirmation | Introduce earlier vendor deadlines and automated escalations | Vendor Management | High |
| Incomplete audit evidence | Missing approval documentation | Configure mandatory evidence validation before closure | Privacy Operations | High |
| Third-party SLA below target | Delayed vendor responses | Review contractual SLAs and escalation procedures | Vendor Management | Medium |
| Extended verification time | Manual verification dependencies | Introduce approved alternative verification methods | Privacy Lead | Medium |

These findings and corrective actions are fictional examples.

 13. Data quality and reporting controls

To ensure the accuracy and reliability of reported metrics, the organization shall implement the following controls:

- Reconcile the DSR tracker against all approved intake channels.
- Validate mandatory fields and request timestamps.
- Remove confirmed duplicate records from reporting calculations.
- Verify statutory deadlines and extension approvals.
- Ensure consistent metric definitions across reporting periods.
- Protect calculated fields against unauthorized modifications.
- Maintain historical reporting snapshots.
- Document corrections and restatements of previously reported figures.
- Restrict dashboard access to authorized personnel.
- Avoid displaying unnecessary personally identifiable information in leadership reports.
- Obtain Privacy Lead approval before distributing monthly reports.

All reported metrics must be traceable to underlying request records and supporting evidence.

 Recommendations

- Implement a centralized and automated DSR performance dashboard integrated with the SLA tracker.
- Establish standardized metric definitions, calculation methodologies, and reporting responsibilities.
- Prioritize 100% statutory deadline adherence and zero unauthorized disclosures.
- Implement automated alerts for overdue requests, incomplete evidence, and pending approvals.
- Monitor identity-verification effectiveness without creating unnecessary barriers for legitimate requesters.
- Conduct monthly root cause analysis for missed performance targets.
- Establish vendor-specific performance monitoring and escalation procedures.
- Use historical performance trends to support resource allocation and workload management.
- Implement mandatory data quality validation before generating leadership reports.
- Review performance targets quarterly based on operational maturity, request volumes, and regulatory requirements.
- Maintain an auditable corrective action register for identified control weaknesses.
- Use metrics to drive continuous improvement rather than solely measuring request closure volumes.

Open questions

- What is the organization's current monthly volume of Data Subject Rights Requests?
- What are the existing baseline performance levels for each proposed metric?
- Which privacy management or reporting tools are currently available?
- Can the existing DSR management system automatically calculate statutory deadlines and performance metrics?
- Who is responsible for validating and approving monthly leadership reports?
- What contractual SLA requirements apply to third-party service providers?
- How should metrics be segmented across jurisdictions, business units, and request types?
- What reporting thresholds should trigger senior management or Legal escalation?
- How will requester satisfaction and accessibility feedback be collected?
- What resources are available to address increasing request volumes?
- What is the approved retention period for historical dashboards and performance reports?
- How frequently should performance targets and metric definitions be reassessed?

 Implementation note

This metrics framework is designed for a fictional Data Subject Rights Operating Model and is aligned with the previously defined Intake Workflow, Identity-Verification Standard, Exception Matrix, SLA Tracker Specification, and Response Templates.

All performance figures, operational targets, dashboard results, and corrective action examples are illustrative. Actual performance baselines, reporting capabilities, regulatory requirements, and management-approved targets must be validated before implementation. A functioning dashboard has not been deployed or tested against actual organizational data.
