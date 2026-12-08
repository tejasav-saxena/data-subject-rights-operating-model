# Exception Matrix

Exception catalogue

This exception matrix establishes a standardized approach to handling Data Subject Rights Requests (DSRRs) that cannot be fulfilled through the standard operating procedure. It ensures that exceptions are legally justified, appropriately approved, consistently communicated, and supported by sufficient audit evidence.

The following exception categories are covered:

| Exception ID | Exception category | Potential outcome |

| EX-01 | Legal hold or ongoing litigation | Partial fulfillment or refusal of affected actions |
| EX-02 | Manifestly unfounded or excessive requests | Refusal or reasonable fee, where permitted |
| EX-03 | Third-party personal data | Redaction and partial fulfillment |
| EX-04 | Backup and archived data | Controlled deletion or deferred physical removal |
| EX-05 | Downstream and third-party deletion | Coordinated fulfillment |
| EX-06 | Mandatory statutory retention | Partial fulfillment or restricted retention |
| EX-07 | Failed identity verification | Temporary pause or justified refusal |
| EX-08 | Complex or high-volume requests | Regulatory deadline extension, where permitted |
| EX-09 | Confidential or legally privileged information | Partial fulfillment or refusal |
| EX-10 | Technical or system limitations | Remediation and controlled fulfillment |
| EX-11 | Suspected fraud or impersonation | Temporary pause and investigation |
| EX-12 | Disputed accuracy of personal data | Investigation, correction, or restriction |

Trigger condition

| Exception | Trigger condition |

| Legal hold | Requested data is subject to a documented legal hold, litigation, or investigation-related preservation requirement. |
| Manifestly unfounded or excessive request | Documented evidence demonstrates that the request meets the applicable legal threshold for being manifestly unfounded or excessive. |
| Third-party data | Requested records contain identifiable information about other individuals whose rights may be adversely affected by disclosure. |
| Backup data | Eligible personal data remains within immutable backups or disaster recovery environments where selective deletion is not reasonably feasible. |
| Downstream deletion | Personal data has been transferred to processors, service providers, or other recipients requiring coordinated action. |
| Mandatory retention | Applicable legislation requires the organization to retain specific personal data for a defined period. |
| Failed verification | The requester cannot satisfy the applicable identity-verification requirements after reasonable alternatives have been offered. |
| Complex request | The volume, complexity, or number of requests makes fulfillment within the original deadline impracticable despite reasonable efforts. |
| Confidential information | Requested records contain legally privileged information or information protected by an applicable disclosure exemption. |
| Technical limitations | A documented system limitation prevents standard extraction, correction, or deletion of personal data. |
| Suspected fraud | Credible evidence indicates impersonation, account compromise, forged documentation, or unauthorized representation. |
| Disputed accuracy | The requester challenges the accuracy of personal data, but the organization cannot immediately establish which information is correct. |

Routine operational delays, staff shortages, missed internal SLAs, or stakeholder unavailability must not independently justify a statutory exception.

Action steps

EX-01: Legal hold

1. Confirm the existence, validity, and scope of the legal hold with the Legal Team.
2. Identify the specific records subject to preservation.
3. Suspend deletion or modification of affected records where preservation requires it.
4. Continue processing unaffected portions of the request.
5. Obtain Legal approval for any refusal or limitation.
6. Communicate the applicable outcome to the requester.
7. Review the exception when the legal hold expires.

Data subject to an active legal hold must never be deleted in violation of the preservation requirement.

 EX-02: Manifestly unfounded or excessive requests

1. Review the request history and supporting evidence.
2. Assess whether the applicable statutory threshold is satisfied.
3. Consider whether clarification or narrowing the request would resolve the issue.
4. Obtain Privacy and Legal approval.
5. Apply a reasonable fee or refuse the request only where legally permitted.
6. Communicate the reasons and available complaint or appeal mechanisms.

Repeated requests alone must not automatically be classified as excessive.

 EX-03: Third-party personal data

1. Identify information relating to other individuals.
2. Assess the potential impact of disclosure on their rights.
3. Determine whether redaction, anonymization, or extraction is possible.
4. Prepare a redacted response.
5. Obtain Privacy Team approval.
6. Securely disclose the releasable information.

 EX-04: Backup and archived data

1. Identify affected backup environments and retention schedules.
2. Delete eligible personal data from active production systems.
3. Assess whether selective backup deletion is technically feasible.
4. Where immediate removal is not feasible and legally permissible, place affected backup data beyond ordinary use.
5. Ensure deleted information is not reintroduced into production during restoration.
6. Track final removal through the approved backup lifecycle.
7. Document technical limitations and obtain Privacy and Engineering approval.

 EX-05: Downstream and third-party deletion

1. Identify processors, vendors, and relevant data recipients.
2. Determine contractual and statutory notification obligations.
3. Issue authorized deletion or correction instructions.
4. Establish completion deadlines and follow-up activities.
5. Obtain confirmation or other appropriate evidence of fulfillment.
6. Escalate non-responsive vendors to Privacy, Legal, and Vendor Management.
7. Communicate the verified fulfillment status without making unsupported claims.

 EX-06: Mandatory statutory retention

1. Identify the applicable statutory retention obligation.
2. Confirm the specific records and required retention period.
3. Obtain Legal confirmation.
4. Delete eligible records not subject to retention.
5. Restrict retained information to authorized purposes.
6. Schedule deletion following expiration of the retention requirement.

EX-07: Failed identity verification

1. Suspend sensitive disclosure, correction, or deletion activities.
2. Inform the requester that verification could not be completed.
3. Offer reasonable alternative verification methods.
4. Escalate unresolved cases to the Privacy Team.
5. Refuse fulfillment only where identity cannot reasonably be established and applicable law permits refusal.
6. Provide the available appeal or grievance mechanism.

EX-08: Complex or high-volume requests

1. Assess the complexity, scope, and volume of the request.
2. Determine whether a statutory extension is available.
3. Obtain Privacy Team approval.
4. Notify the requester within the legally required notification period.
5. Explain the reason for the extension and revised deadline.
6. Continue processing available information.
7. Monitor progress against the revised deadline.

 EX-09: Confidential or legally privileged information

1. Identify potentially protected information.
2. Refer the relevant records to the Legal Team.
3. Confirm the applicable disclosure exemption.
4. Redact or separate protected information.
5. Release all remaining eligible personal data.
6. Document the legal justification for withholding information.

EX-10: Technical or system limitations

1. Document the technical limitation and affected systems.
2. Engage Engineering and relevant data owners.
3. Evaluate alternative extraction, correction, or deletion methods.
4. Establish a remediation plan with accountable owners.
5. Continue fulfillment of unaffected portions.
6. Escalate potential statutory deadline breaches to Privacy and Legal.

Technical limitations alone must not be treated as a legal exemption.

 EX-11: Suspected fraud or impersonation

1. Temporarily suspend sensitive fulfillment activities.
2. Preserve relevant verification records and security logs.
3. Escalate the case to Information Security and Privacy.
4. Conduct enhanced identity verification.
5. Resume processing if the requester is successfully verified.
6. Escalate confirmed fraud through the incident management process.

 EX-12: Disputed accuracy

1. Identify the personal data being disputed.
2. Review authoritative records and supporting evidence.
3. Restrict processing of disputed information where legally required.
4. Correct information once its accuracy has been established.
5. Notify relevant recipients where required.
6. Document the investigation and final decision.

Partial fulfilment

The organization must fulfill all eligible portions of a request unless a specific legal or security restriction prevents it.

The handler must categorize affected information as:

- Releasable: Information that can be disclosed without restriction.
- Correctable: Information that can be updated after appropriate validation.
- Deletable: Information eligible for immediate deletion.
- Restricted: Information subject to legal, security, or privacy restrictions.
- Pending: Information awaiting verification, investigation, or third-party confirmation.

For example, if a customer requests deletion of their personal data, but financial transaction records must be retained under applicable legislation, the organization should delete eligible marketing and profile information while retaining only the legally required financial records.

Each withheld or retained data category must have a documented justification, accountable owner, and review date where applicable.

One blocked record must not automatically prevent fulfillment of the entire request.

Legal basis

The following provisions provide an illustrative GDPR-based legal reference matrix. For requests governed by other regulations, the Privacy and Legal teams must identify the equivalent applicable provisions before approving an exception.

| Exception | Legal basis and reasoning |

| EX-01: Legal hold | GDPR Article 17(3)(e): Erasure may be refused where processing is necessary for establishing, exercising, or defending legal claims. |
| EX-02: Unfounded or excessive request | GDPR Article 12(5): A reasonable fee or refusal may be permitted where the controller demonstrates that the request is manifestly unfounded or excessive. |
| EX-03: Third-party data | GDPR Article 15(4): Providing a copy of personal data must not adversely affect the rights and freedoms of others. |
| EX-04: Backup data | GDPR Articles 17, 5(1)(e), and 32: Erasure, storage limitation, and security obligations apply. Backup limitations do not create an automatic exemption from erasure. |
| EX-05: Downstream deletion | GDPR Articles 19 and 28(3)(e), and Article 17(2) where applicable: Relevant recipients must be notified as required, and processors must assist controllers with rights fulfillment. |
| EX-06: Mandatory retention | GDPR Article 17(3)(b): Erasure may be refused where processing is necessary to comply with an applicable legal obligation. |
| EX-07: Failed verification | GDPR Articles 12(2), 12(6), and 11(2), where applicable: Additional information may be requested when reasonable doubts exist regarding identity. |
| EX-08: Complex request | GDPR Article 12(3): The response period may be extended by two further months where necessary, considering the complexity and number of requests. |
| EX-09: Confidential information | GDPR Article 15(4) and applicable national laws: Restrictions must be supported by a specific protection or legally recognized exemption. |
| EX-10: Technical limitations | GDPR Articles 12(2), 17, and 25: Organizations must facilitate rights and implement appropriate measures. Technical limitations are not an independent legal exemption. |
| EX-11: Suspected fraud | GDPR Articles 12(6), 5(1)(f), and 32: Proportionate verification and security measures protect against unauthorized disclosure and processing. |
| EX-12: Disputed accuracy | GDPR Articles 16 and 18(1)(a): Individuals may request rectification and restriction while disputed accuracy is verified. |

The applicable legal provision, jurisdiction, supporting facts, and necessity of the exception must be documented separately for every request. A previous approval must not automatically justify a new exception.

 Approver

| Exception | Primary approver | Secondary reviewer |

| Legal hold | Legal Counsel | Privacy Lead |
| Unfounded or excessive request | Privacy Lead | Legal Counsel |
| Third-party data | Privacy Lead | Legal Counsel for complex cases |
| Backup data | Privacy Lead | Engineering Lead |
| Downstream deletion | Privacy Lead | Vendor Management |
| Mandatory retention | Legal Counsel | Privacy Lead |
| Failed verification | Privacy Lead | Information Security, where necessary |
| Deadline extension | Privacy Lead | Legal Counsel for disputed cases |
| Confidential information | Legal Counsel | Privacy Lead |
| Technical limitations | Privacy Lead | Engineering Lead |
| Suspected fraud | Information Security Lead | Privacy Lead |
| Disputed accuracy | Privacy Lead | Relevant Data Owner |

Handlers may independently perform routine administrative actions, such as requesting clarification, initiating approved verification retries, and routing requests to relevant stakeholders.

Refusals, statutory extensions, significant disclosure restrictions, and deviations from approved procedures require documented approval.

Proposed internal approval SLAs:

- Standard exception review: Within two business days.
- Complex legal exception review: Within three business days.
- High-risk security or fraud escalation: Within four business hours.
- Potential regulatory deadline breach: Immediate escalation.

Where the organization has a designated Data Protection Officer, the DPO should provide independent advice and oversight without compromising their statutory independence.

Requester communication

All exception-related communications must be clear, transparent, proportionate, and provided within applicable statutory deadlines.

The communication should include:

- Request reference number.
- Current request status.
- Reason for the limitation, where disclosure is legally permitted.
- Information or actions already fulfilled.
- Outstanding activities and next steps.
- Revised statutory deadline, where a valid extension applies.
- Available complaint, appeal, or grievance redressal mechanisms.

 Legal hold or mandatory retention

"We have processed the eligible portions of your deletion request. Certain information must be retained to comply with applicable legal obligations or preservation requirements. This information will be retained only for authorized purposes and for the period required."

 Deadline extension

"Due to the complexity and scope of your request, additional time is required to complete our review. In accordance with applicable privacy legislation, we are extending the response period to [revised deadline]. We will continue processing your request during this period."

Third-party information

"We have fulfilled your access request to the extent permitted by applicable law. Certain information has been redacted to protect the rights and privacy of other individuals."

Failed identity verification

"We were unable to complete the identity verification required to process your request. To protect personal information, we require additional verification. Please contact our Privacy Team to discuss available alternative verification methods."

Backup limitations

"Eligible personal data has been removed from our active systems. Residual copies may remain in protected backup environments until they are removed through the applicable backup retention lifecycle. Appropriate safeguards are in place to prevent unauthorized use or restoration of this information."

Downstream deletion

"We have completed the applicable actions within our systems and issued relevant instructions to our service providers. Confirmation of certain downstream activities remains pending. We will communicate further information as appropriate."

 Refusal of request

"Following a review of your request, we are unable to fulfill [specific portion] because [applicable reason]. We have completed all remaining eligible actions. You may contact our Privacy Team to request a review of this decision or exercise your applicable complaint and appeal rights."

Handlers must not disclose confidential investigation details, privileged legal advice, internal fraud detection methods, security configurations, or third-party personal information.

 Documentation

Every exception must be recorded in a centralized DSR exception register to ensure accountability, traceability, and audit readiness.

The register must contain the following fields:

| Field | Description |
| Exception ID | Unique exception reference number |
| DSR request ID | Associated data subject request |
| Request type | Access, deletion, correction, or other applicable right |
| Exception category | Applicable exception classification |
| Date identified | Date the exception was detected |
| Applicable jurisdiction | Relevant privacy regulation |
| Trigger evidence | Supporting facts and evidence |
| Affected data | Records, systems, and data categories impacted |
| Legal basis | Applicable statutory provision |
| Decision rationale | Explanation of why the exception applies |
| Alternatives considered | Less restrictive fulfillment options evaluated |
| Partial fulfillment | Actions completed despite the exception |
| Risk assessment | Potential privacy, legal, and operational impact |
| Approver | Name and role of approving authority |
| Approval timestamp | Date and time of approval |
| Requester notification | Copy and timestamp of communication |
| Original deadline | Initial statutory response deadline |
| Revised deadline | Approved extension, where legally permitted |
| Remediation owner | Individual responsible for outstanding actions |
| Review date | Date for reassessment of the exception |
| Closure evidence | Evidence supporting final resolution |
| Final status | Open, pending, approved, rejected, or closed |

All exception records must be protected through role-based access controls, appropriate encryption, audit logging, and approved retention schedules.

The Privacy Team should periodically review exception trends, recurring technical limitations, overdue approvals, vendor-related delays, and regulatory deadline breaches to identify opportunities for control improvement.

The organization must ensure that an independent auditor can reconstruct the complete decision-making process using the exception register and supporting evidence.

Implementation note

This exception matrix is designed for a fictional organizational operating model. GDPR is used as the primary illustrative legal framework. Internal approval SLAs, stakeholder responsibilities, and escalation thresholds are proposed controls. Exceptions must be validated against the applicable jurisdiction, including CCPA/CPRA and the DPDP Act where relevant, before implementation.
