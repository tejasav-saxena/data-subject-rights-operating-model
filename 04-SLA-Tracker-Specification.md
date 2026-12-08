# SLA Tracker Specification

 Columns

The Data Subject Rights Request (DSRR) SLA tracker shall serve as the centralized system of record for monitoring request volumes, regulatory deadlines, ownership, verification, exceptions, escalations, and fulfillment activities.

The tracker shall contain the following fields:

| Column | Description | Requirement |

| Request ID | Unique identifier assigned to each request | Mandatory |
| Type Code | Standardized code identifying the requested right | Mandatory |
| Request Channel | Email, privacy portal, telephone, or customer support | Mandatory |
| Source Reference | Reference to the original request or communication | Mandatory |
| Received Date | Date the organization first received the request | Mandatory |
| Jurisdiction | Applicable privacy regulation | Mandatory |
| Verification Level | Level 1, Level 2, or Level 3 | Conditional |
| Verification Status | Pending, verified, failed, or not required | Mandatory |
| Verification Date | Date identity verification was completed | Conditional |
| Statutory Deadline | Original legally applicable response deadline | Mandatory |
| Internal Target Date | Operational target preceding the statutory deadline | Mandatory |
| Extension Approved | Yes or No | Mandatory |
| Extension Reason | Documented justification for an extension | Conditional |
| Extension Approval Reference | Reference to the authorized approval | Conditional |
| Extension Notification Date | Date the requester was informed | Conditional |
| Revised Deadline | Approved extended statutory deadline | Conditional |
| Effective Deadline | Original or validly extended deadline | Calculated |
| Assigned Owner | Individual responsible for request fulfillment | Mandatory |
| Assigned Department | Responsible business or technical function | Mandatory |
| Request Status | Current stage of the request | Mandatory |
| Exception Code | Applicable exception matrix reference | Conditional |
| Next Action | Specific outstanding activity | Conditional |
| Next Action Due Date | Deadline for the outstanding activity | Conditional |
| Last Updated | Timestamp of the latest activity | Automatic |
| Days Remaining | Calendar days remaining before the effective deadline | Calculated |
| SLA Consumption | Percentage of the available response period elapsed | Calculated |
| Escalation Level | Current SLA escalation threshold | Calculated |
| Response Date | Date the substantive response was communicated | Conditional |
| Closure Date | Date all applicable closure requirements were satisfied | Conditional |
| Final Outcome | Fulfilled, partially fulfilled, refused, or withdrawn | Conditional |
| Evidence Reference | Secure link to supporting evidence and approvals | Mandatory at closure |

Request type codes

| Code | Request type |

| ACC | Access |
| REC | Rectification |
| DEL | Erasure or deletion |
| POR | Data portability |
| RES | Restriction of processing |
| OBJ | Objection to processing |
| WDC | Withdrawal of consent |
| GRV | Grievance redressal |
| OPT | Opt-out request |

Requests involving multiple rights should be recorded under one parent request with separately tracked fulfillment activities.

The tracker must not store unnecessary personal data, identity documents, passwords, or copies of sensitive records. Supporting information should be maintained in an appropriately secured evidence repository.

Deadline calculation

The tracker shall calculate statutory deadlines based on the applicable privacy regulation and request type.

GDPR Article 12(3) shall serve as the primary reference for the one-month deadline calculation.

 Calculation rules

1. The response period begins from the applicable date of receipt, subject to any legally recognized adjustment.
2. The standard GDPR response deadline is one calendar month, not a fixed period of 30 days.
3. The deadline falls on the corresponding calendar date in the following month.
4. If the following month does not contain the corresponding date, the deadline falls on the last day of that month.
5. Where the applicable EU time-calculation rules require it, a deadline falling on a Saturday, Sunday, or public holiday moves to the next working day.
6. Internal SLA targets should be set earlier than statutory deadlines to provide sufficient time for review and escalation.
7. Identity verification must not automatically reset or suspend the statutory deadline. Any legally permitted adjustment must be documented and approved.
8. Under GDPR, the response period may be extended by two further months where necessary, considering the complexity and number of requests.
9. The requester must be informed of the extension and its reasons within the original one-month response period.
10. An extension must not become effective in the tracker until its legal justification, approval, and required requester notification have been recorded.

 Tracker calculation logic

- Original deadline = Received date plus one calendar month, adjusted according to applicable deadline rules.
- Internal target date = Earlier of received date plus 25 calendar days or five calendar days before the statutory deadline.
- Revised deadline = Received date plus three calendar months for a valid GDPR extension, adjusted according to applicable deadline rules.
- Effective deadline = Revised deadline if the extension is valid; otherwise, the original statutory deadline.
- Days remaining = Effective deadline minus current date.
- SLA consumption = (Elapsed calendar days / Total available calendar days) × 100.

For closed requests, SLA consumption should be calculated using the substantive response date instead of the current date.

Worked example

| Field | Example |

| Request ID | DSR-2026-001 |
| Request type | Access |
| Received date | 12 January 2026 |
| Verification completed | 15 January 2026 |
| Original statutory deadline | 12 February 2026 |
| Internal target date | 6 February 2026 |
| Extension approval date | 2 February 2026 |
| Extension notification date | 3 February 2026 |
| Revised statutory deadline | 13 April 2026 |
| Final response date | 25 March 2026 |
| SLA outcome | Completed within the valid extended deadline |

The unadjusted extended deadline is 12 April 2026, which falls on a Sunday. Assuming the applicable EU deadline calculation rules and no relevant public holiday on the following Monday, the deadline moves to 13 April 2026.

The verification completion date does not automatically change the original deadline.

Separate deadline calculation rules must be configured for CCPA/CPRA, the DPDP Act, and other applicable regulations. GDPR deadlines must not be applied universally.

 Status vocabulary

The tracker shall use a controlled list of statuses to ensure consistent reporting and operational accountability.

| Status | Definition | Transition condition |

| Received | Request has been registered | Request is assigned for initial assessment |
| Verifying | Identity or authorization verification is underway | Verification is completed or an exception is raised |
| In Progress | Request has been classified and fulfillment has started | Data collection or fulfillment progresses |
| Awaiting Requester | Additional information or clarification is required | Required information is received or a decision is approved |
| Awaiting Third Party | Action or confirmation is pending from an external provider | Third-party evidence is received |
| Exception Review | A non-standard condition requires assessment or approval | Exception decision is documented |
| Pending Approval | Fulfillment or response requires authorized approval | Approval is received |
| Ready for Response | Required actions and response review are complete | Response is securely communicated |
| Response Sent – Actions Pending | A response has been issued but follow-up activities remain | Outstanding obligations are completed |
| Closed | All applicable obligations and documentation are complete | Final status |

Extension approval and overdue status shall be maintained as separate tracking fields rather than replacing the operational status.

For example, a request can simultaneously be awaiting third-party confirmation, operating under an approved extension, and approaching its revised deadline.

Closure criteria

A request may only be marked as closed when:

- Required identity verification has been completed or an approved alternative outcome has been documented.
- All applicable fulfillment activities have been completed.
- Any refusal or partial fulfillment has been appropriately approved.
- The requester has received the required substantive response.
- Required downstream actions have been completed or formally resolved under an approved, legally permissible arrangement.
- Supporting evidence and approvals have been recorded.
- The final outcome and closure date have been documented.

An acknowledgement, extension notice, or incomplete vendor confirmation must not independently qualify as request closure.

 Alerts

Automated alerts shall be generated based on the percentage of the effective statutory response period consumed.

| SLA consumption | Escalation level | Notification recipient | Required action |

| Below 75% | Normal | Assigned owner | Continue processing and monitor progress |
| 75% | Warning | Assigned owner and Privacy Operations | Review outstanding actions and confirm completion plan |
| 90% | Critical | Assigned owner, Privacy Lead, and Department Manager | Prioritize fulfillment and resolve blockers immediately |
| 100% | Deadline reached | Privacy Lead, Department Manager, and Legal | Confirm response status and initiate urgent escalation |
| Above 100% | Overdue | Privacy Lead, Legal, and relevant leadership | Assess potential non-compliance and initiate corrective action |

Additional alert conditions

- Internal target date reached without completion.
- Request remains unassigned for more than one business day.
- Verification remains unresolved for more than five calendar days.
- No activity has been recorded for three business days.
- Third-party fulfillment exceeds its assigned internal deadline.
- Exception approval exceeds its defined approval SLA.
- An extension is being considered but the original notification deadline is approaching.
- Mandatory tracker information is missing.
- A substantive response has been issued but follow-up obligations remain overdue.

Alerts should be generated when a threshold is first crossed and repeated according to the escalation schedule until the required action is completed.

The tracker must distinguish between a request that is due today and one that is already overdue. A request becomes overdue after the applicable deadline expires without the required response.

Views

The tracker shall provide predefined operational views to support monitoring, prioritization, and reporting.

| View | Filter criteria | Review frequency |

| Overdue Requests | Effective deadline has expired and required response remains outstanding | Daily |
| Due Today | Effective deadline equals the current date | Daily |
| Due This Week | Effective deadline falls within the current calendar week | Daily |
| Critical Requests | SLA consumption is at or above 90% and response is outstanding | Daily |
| Warning Requests | SLA consumption is between 75% and 90% | Daily |
| Unassigned Requests | Assigned owner is missing or inactive | Daily |
| Verification Pending | Verification status is pending or failed | Daily |
| Exception Requests | Active exception code or pending exception approval | Daily |
| Awaiting Third Party | Request status is awaiting third party | Daily |
| Extension Candidates | Requests with documented complexity and potential deadline risk | Daily |
| Outstanding Follow-up | Response sent but fulfillment activities remain open | Daily |
| Requests by Owner | Grouped by assigned owner and department | Weekly |
| Extended Requests | Valid extension has been recorded | Weekly |
| Closed Requests | Closure date falls within the selected reporting period | Weekly |
| Data Quality Issues | Missing mandatory fields, invalid dates, or duplicate records | Weekly, with automated daily checks |

The Privacy Lead shall review daily operational views at the beginning of each business day.

A designated Deputy Privacy Lead shall assume monitoring and escalation responsibilities during planned or unplanned absences.

Weekly reviews shall evaluate workload distribution, recurring exceptions, third-party delays, and potential process improvements.

Data quality

The organization shall implement automated validation and periodic reconciliation to ensure the tracker remains accurate, complete, and reliable.

Mandatory validation controls

- Every request must have a unique request ID.
- Received date, jurisdiction, request type, owner, and status must be populated.
- Verification date cannot precede the received date.
- Closure date cannot precede the response date where a response is required.
- Revised deadlines cannot be applied without valid extension approval and notification evidence.
- Closed requests must contain a final outcome and supporting evidence reference.
- Assigned owners must be active and authorized personnel.
- Exception codes must correspond to the approved exception matrix.
- Calculated deadlines and SLA fields must be protected against unauthorized manual modification.

Duplicate detection

Potential duplicate requests should be identified using:

- Original communication reference.
- Pseudonymized requester identifier.
- Request type.
- Receipt timestamp.
- Existing open request references.

Potential duplicates must be reviewed before merging. A new request from the same individual must not automatically be treated as a duplicate.

Where duplicate submissions are confirmed, the original receipt date must be preserved and the related communications linked to the primary request.

Source reconciliation

The Privacy Operations Team shall reconcile the tracker against the following sources every business day:

- Privacy inbox.
- Customer support tickets.
- Privacy portal submissions.
- Telephone request logs.
- Requests forwarded by internal departments.
- Other approved intake channels.

Any request identified outside the tracker must be registered immediately using its original receipt date.

A weekly reconciliation report shall document:

- Total requests received across source channels.
- Total requests registered in the tracker.
- Duplicate submissions identified.
- Unregistered requests discovered.
- Missing mandatory information.
- Corrective actions and accountable owners.

Monthly data quality reviews shall assess recurring discrepancies and determine whether additional automation or process improvements are required.

## Test data

The following ten fictional requests are designed to validate deadline calculations, request classification, exception handling, escalation thresholds, and operational views.

Test assumptions:

- Reporting date: 20 April 2026.
- GDPR deadline calculations are used for GDPR requests.
- Saturdays and Sundays are non-working days for applicable deadline adjustments.
- No additional public holidays are assumed for this test.
- Non-GDPR deadlines must be populated using separately approved jurisdiction-specific rules.

| Request ID | Type | Received date | Effective deadline | Owner | Status | Exception |

| DSR-001 | ACC | 20 Mar 2026 | 20 Apr 2026 | Privacy Analyst | In Progress | EX-03, EX-09 |
| DSR-002 | DEL | 10 Mar 2026 | 10 Apr 2026 | Legal Analyst | Exception Review | EX-01, EX-06 |
| DSR-003 | REC | 10 Apr 2026 | 11 May 2026 | Data Owner | In Progress | EX-12 |
| DSR-004 | POR | 31 Mar 2026 | 30 Apr 2026 | Engineering | In Progress | EX-10 |
| DSR-005 | RES | 25 Mar 2026 | 27 Apr 2026 | Privacy Analyst | Verifying | EX-07 |
| DSR-006 | OBJ | 23 Mar 2026 | 23 Apr 2026 | Privacy Lead | Exception Review | EX-02 |
| DSR-007 | WDC | 15 Apr 2026 | 15 May 2026 | Marketing Operations | Closed | None |
| DSR-008 | GRV | 8 Apr 2026 | Per applicable DPDP rule | Privacy Lead | Exception Review | EX-11 |
| DSR-009 | OPT | 17 Apr 2026 | 8 May 2026 | Marketing Operations | In Progress | None |
| DSR-010 | DEL | 2 Feb 2026 | 4 May 2026 | Vendor Management | Awaiting Third Party | EX-04, EX-05, EX-08 |

DSR-009 assumes a California sale/sharing opt-out request subject to a maximum response period of 15 business days. It must be processed as soon as feasibly possible.

DSR-010 assumes a valid GDPR extension approved and communicated before the original statutory deadline.

Expected test results

| Request ID | SLA consumption | Expected tracker behavior |

| DSR-001 | 100% | Deadline reached; immediate escalation |
| DSR-002 | 132% | Overdue; Legal and leadership escalation |
| DSR-003 | 32% | Normal monitoring |
| DSR-004 | 67% | Normal statutory monitoring; technical exception remains open |
| DSR-005 | 79% | Warning alert and verification escalation |
| DSR-006 | 90% | Critical escalation and exception review |
| DSR-007 | 7% | Closed within deadline, assuming response on 17 April |
| DSR-008 | Not calculated | Missing jurisdiction-specific deadline flagged for immediate resolution |
| DSR-009 | 5% | Normal monitoring; process without unnecessary delay |
| DSR-010 | 85% | Warning alert and vendor follow-up |

Additional validation scenarios

| Test scenario | Expected result |

| Request received on 31 January 2026 | Deadline adjusts to 2 March 2026 under the assumed GDPR calendar rules |
| Deadline falls on a Sunday | Deadline moves to the next applicable working day |
| Duplicate request submission | Records are linked after review and original receipt date is preserved |
| Verification remains pending | Statutory deadline continues unless a legally permitted adjustment is approved |
| Extension approved without required notification | Original deadline remains effective |
| Request marked closed without supporting evidence | Closure validation fails |
| Third-party confirmation remains outstanding | Request remains open or in response sent – actions pending status |
| Assigned owner becomes inactive | Ownership alert is generated |
| Missing statutory deadline | Request appears in the data quality and urgent review views |
| Request reaches exactly 100% SLA consumption | Deadline-reached alert is generated without prematurely classifying the request as overdue |

 Test acceptance criteria

- All request types and exception categories are represented.
- Deadline calculations match the applicable jurisdictional rules.
- Escalation thresholds produce the expected alerts.
- Duplicate records do not inflate request volumes.
- Requests cannot be closed prematurely.
- Missing deadlines and mandatory information are flagged.
- Extensions cannot conceal overdue requests.
- Operational views display the correct requests.

These are desk-based test scenarios and expected results. Automated testing must be completed in the implemented tracker before production deployment.

Monthly metrics

The Privacy Lead shall prepare a monthly leadership report containing five standardized performance indicators.

 1. Request volume

Definition: Total number of unique requests received during the reporting month.

Calculation: Count of unique parent request IDs with a received date within the reporting month.

Confirmed duplicate submissions are excluded.

2. On-time response rate

Definition: Percentage of requests whose effective statutory deadline falls within the reporting month and for which the required substantive response was provided on or before that deadline.

Calculation:

On-time response rate = (Requests responded to on time / Total requests requiring a response by a deadline within the reporting month) × 100

Open requests that have missed their deadline must remain in the denominator.

Proposed target: 100%.

 3. Extension rate

Definition: Percentage of requests originally due during the reporting month that received a valid statutory extension.

Calculation:

Extension rate = (Requests with a valid extension / Total requests originally due during the reporting month) × 100

A high extension rate should trigger investigation into workload, request complexity, and operational efficiency.

4. Exception rate

Definition: Percentage of unique requests received during the reporting month that required at least one documented exception, measured as of the reporting cutoff.

Calculation:

Exception rate = (Unique requests with one or more exceptions / Total unique requests received during the reporting month) × 100

Requests involving multiple exceptions must be counted only once. Subsequent changes to the reporting cohort should be recorded transparently.

 5. Overdue count

Definition: Total number of requests with an expired effective statutory deadline and an outstanding required substantive response at the end of the reporting month.

Calculation: Count of open requests where the effective deadline has expired and the required response remains outstanding.

Proposed target: Zero.

 Illustrative monthly leadership report

| Metric | Monthly result | Target |

| Request volume | 50 | Informational |
| On-time response rate | 98% | 100% |
| Extension rate | 6% | Monitor trend |
| Exception rate | 12% | Monitor trend |
| Overdue count | 1 | 0 |

The illustrative results assume 50 requests received, 50 requests due, 49 timely responses, three valid extensions among 50 originally due requests, six exception-bearing requests in the received cohort, and one outstanding overdue request at month-end.

These figures are fictional and are not derived from actual organizational performance or the ten test records.

All monthly reports must use consistent definitions, reporting periods, cutoff dates, and calculation methods to ensure accurate month-to-month comparisons.

Implementation note

This SLA tracker specification is designed for a fictional Data Subject Rights Operating Model. GDPR serves as the primary illustrative regulatory framework. Internal SLA targets, escalation thresholds, ownership requirements, and reporting controls are proposed operational standards.

Jurisdiction-specific deadlines, public holiday calendars, verification-related deadline adjustments, and extension requirements must be validated by Legal and Privacy stakeholders before implementation. The specification and test scenarios have been documented, but a functioning tracker has not yet been built or tested in a live environment.
