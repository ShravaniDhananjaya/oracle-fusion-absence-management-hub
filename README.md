  oracle-fusion-absence-management-hub

   Global Absence Management | Oracle Fusion HCM | Functional Configuration | Implementation | Support | Analytics

[![Oracle Fusion HCM](https://img.shields.io/badge/Oracle-Fusion%20HCM-red)](https://www.oracle.com/human-capital-management/)
[![Documentation](https://img.shields.io/badge/Documentation-MkDocs-blue)](https://www.mkdocs.org/)
[![Status](https://img.shields.io/badge/Project-Active-success)]( )
[![Contributions](https://img.shields.io/badge/Contributions-Welcome-brightgreen)](CONTRIBUTING.md)

Welcome to the Oracle Fusion Absence Management Hub, an open knowledge repository dedicated to understanding, designing, configuring, implementing, validating and supporting Oracle Fusion Cloud HCM Absence Management.

This repository provides a structured functional and technical knowledge base for consultants, HR professionals, implementation teams, support analysts, testers and Oracle Fusion learners working with global absence management requirements.

The objective is to connect business requirements with Oracle Fusion configurations, country-specific employment policies, accrual calculations, employee eligibility, global mobility, operational validation and reporting.



 ** 1. Project Vision**

Global organizations operate across multiple countries, legal entities, business units and employee categories.

Managing employee absences across these environments requires more than configuring a single Annual Leave plan.

It requires an integrated approach covering:

- Country-specific leave policies.
- Annual Leave and Rest & Recuperation (R&R).
- Local hires and expatriates.
- Global temporary assignments and global transfers.
- Legal entity and location-based eligibility.
- Accrual calculations and balance reconciliation.
- Probation and waiting periods.
- Public holidays and working schedules.
- Absence approvals and employee transactions.
- Operational controls and reporting.
- Quarterly Oracle Fusion release updates.

This repository aims to create a reusable reference framework for these business and technical requirements.


 ** 2. Project Objectives**

1. Document global absence management business processes.
2. Understand country-specific absence policy requirements.
3. Create reusable Oracle Fusion configuration blueprints.
4. Document Annual Leave and R&R plan structures.
5. Explain accrual, proration and balance calculations.
6. Establish daily absence validation procedures.
7. Develop country-wise and location-wise eligibility matrices.
8. Document global mobility and expatriate scenarios.
9. Maintain Business Requirement Documents (BRDs).
10. Provide SIT, UAT and regression testing templates.
11. Analyse absence-related support tickets and recurring issues.
12. Maintain quarterly Oracle Fusion release documentation.


  **3. Global Country Coverage**

The repository covers the following countries as an initial functional scope.

| Region | Countries |
|---|---|
| Middle East | Bahrain, Iraq, Kuwait, Oman, Qatar, Saudi Arabia, UAE |
| Europe | Austria, Belgium, Czechia, Finland, France, Germany, Ireland, Italy, Lithuania, Netherlands, Poland, Romania, Russia, Spain, Sweden, Switzerland, UK |
| Africa | Algeria, Egypt, Morocco, South Africa, Sudan |
| Americas | Brazil, Canada, Mexico, Peru, United States |
| APAC | Australia, China, Hong Kong, India, Malaysia, New Zealand, Philippines, Singapore, Sri Lanka, Taiwan, Thailand, Vietnam |
| Other | Turkey |

**Country coverage principle:** Each country must have an independently validated policy profile. Regional grouping is for documentation and operational organization only. It must not be treated as a substitute for local employment legislation.

For each country, contributors should document:

- Country and legislation reference.
- Applicable legal employer.
- Work locations.
- Employee categories.
- Annual Leave entitlement.
- Accrual frequency.
- Accrual calculation method.
- Carry-forward rules.
- Maximum balance.
- Probation requirements.
- Public holiday calendar.
- Leave eligibility conditions.
- R&R eligibility, where applicable.
- Leave encashment, where applicable.
- Global mobility considerations.
- Oracle Fusion configuration impact.
- Validation and testing scenarios.
- Source links and verification date.

Do not publish unverified statutory entitlement figures as confirmed legal requirements.


  **4. Global Absence Management Framework**

  ** 4.1 Annual Leave (AL)**

Annual Leave is the regular leave entitlement associated with an employee's employment arrangement.

Key design parameters:

- Annual entitlement.
- Accrual frequency.
- Accrual start date.
- Probation and waiting periods.
- Carry-forward limits.
- Accrual ceiling.
- Forfeiture rules.
- Negative balance allowance.
- Leave application limits.
- Leave encashment.
- Public holiday treatment.

The Annual Leave policy is generally designed around the applicable legal employer, employment terms and country requirements.


   **4.2 Rest & Recuperation (R&R)**

R&R is a location-based employee benefit that may be applicable to eligible assignments or designated work locations.

Key parameters:

- Eligible work location.
- Location category.
- Employee eligibility.
- R&R frequency.
- R&R leave entitlement.
- R&R ticket entitlement.
- Travel benefit conditions.
- Approval requirements.
- Redemption and expiry rules.

R&R Leave and R&R Ticket should be documented as separate business components. A travel ticket is not automatically an absence transaction.


   **4.3 Local Hires**

Local hires are employees hired under the relevant local employment arrangement.

Validation considerations:

- Legal employer.
- Country of employment.
- Work location.
- Local leave entitlement.
- Public holiday calendar.
- People Group.
- Employment category.
- Probation and eligibility.


   **4.4 Expatriates**

Expatriates may work in a country different from their original or home employment location.

Validation considerations:

- Home legal employer.
- Host legal employer.
- Home location.
- Host location.
- Assignment type.
- Assignment duration.
- Employment continuity.
- Annual Leave policy.
- R&R eligibility.
- Applicable holiday calendar.
- Assignment agreement.


   **4.5 Global Temporary Assignment**

A temporary assignment involves an employee working in another country or location for a defined period.

The organization must establish whether home-country employment and accrual continue, whether host-location benefits apply and how the assignment affects absence eligibility.


  ** 4.6 Global Transfer**

A global transfer may involve a change in legal employer and employment arrangement.

Important validation points:

- Transfer effective date.
- Source legal employer.
- Destination legal employer.
- Assignment changes.
- Leave balance treatment.
- Accrual stop/start conditions.
- New plan eligibility.
- Public holiday calendar.
- R&R eligibility.

A three-month assignment threshold may be documented as an organization-specific rule where formally approved.


  **5. Oracle Fusion Absence Management Configuration**

The following components form the core configuration framework.

| Component | Functional purpose |
|---|---|
| Setup and Maintenance | Access and manage configuration tasks |
| Absence Plans | Define entitlement and accrual |
| Absence Types | Define leave categories |
| Eligibility Profiles | Define eligible employees |
| Accrual Matrix | Calculate entitlements based on policy criteria |
| Fast Formula | Implement complex calculation rules |
| Work Schedules | Determine employee working days and hours |
| Public Holiday Calendars | Define applicable non-working days |
| Absence Records | Maintain employee absence transactions |
| Absence Approvals | Manage approval workflows |
| Security Console | Configure roles and security |
| Areas of Responsibility | Support responsibility-based access |
| Transaction Console | Investigate applicable workflow transactions |
| OTBI | Operational reporting |
| BI Publisher | Detailed and formatted reporting |
| HCM Data Loader | Supported bulk data loading |

Configuration must be validated against the relevant Oracle Fusion release and environment.


  **6. Accrual and Balance Calculation Framework**

   **6.1 Closing Balance**

The basic balance reconciliation formula is:

Closing Balance = Opening Balance + Accruals + Adjustments - Leave Taken

Example:

| Component | Days |
|---|---:|
| Opening Balance | 10.00 |
| Accrual | 2.50 |
| Adjustment | 1.00 |
| Leave Taken | 3.00 |
| Closing Balance | 10.50 |

   
   **6.2 Periodic Accrual**

Example using 30 days of annual entitlement and a 365-day calculation basis:

Daily Accrual = 30 / 365

31-day period = 30 / 365 × 31 = 2.55 days.

30-day period = 30 / 365 × 30 = 2.47 days.

Actual Oracle results depend on configured accrual frequency, calculation rules, rounding and plan design.

  
   **6.3 Proration**

Prorated Entitlement = Annual Entitlement / Annual Day Basis × Eligible Days

Example:

30 / 365 × 156 = 12.82 days.

Validate the eligible-day counting method, effective dates, leap-year handling and policy rounding.

  
   **6.4 Calendar Year and Financial Year**

Standard annual leave plans may operate from January 1 to December 31.

Some departments may require an April 1 to March 31 financial-year reporting or entitlement arrangement.

These requirements must be documented independently and configured according to the approved business policy.


  **7. Daily Absence Validation Framework**

Daily validation is required to ensure employee leave balances and transactions are correct.

   Daily validation checklist

- Extract current employee balances.
- Verify historical balances.
- Check accrual processing through the required calculation date.
- Validate absence transactions.
- Review approved and cancelled absences.
- Identify negative balances.
- Identify unusually high balances.
- Verify accrual adjustments.
- Validate employee eligibility.
- Check legal entity and location.
- Validate People Group and assignment information.
- Check public holiday and working schedule treatment.
- Reconcile the calculated balance against Oracle Fusion.
- Document discrepancies and resolutions.

   Exception categories

| Exception | Investigation |
|---|---|
| Negative Balance | Check policy allowance and leave transactions |
| High Balance | Check accrual ceiling and carry-forward |
| Missing Accrual | Check accrual process and employee eligibility |
| Incorrect Balance | Reconcile opening balance, accrual and transactions |
| Incorrect Deduction | Validate work schedule and holiday calendar |
| Wrong Plan Eligibility | Check assignment and eligibility criteria |
| R&R Missing | Validate location-based eligibility |
| Global Transfer Issue | Check effective-dated employment changes |

Corrections must be performed only after verifying the business requirement and approved authorization.


  **8. Absence Ticket Management and Analytics**

The repository includes a ticket analysis framework to identify recurring absence management issues.

Suggested ticket categories:

- Annual Leave balance.
- Accrual calculation.
- Missing accrual.
- R&R Leave.
- R&R Ticket.
- Leave eligibility.
- Public holidays.
- Probation.
- Global transfer.
- Global temporary assignment.
- Opening balance.
- Leave adjustment.
- Approval workflow.
- Employee self-service.

   **Monthly ticket analysis**

Track:

- Total tickets received.
- Tickets resolved.
- Pending tickets.
- Average resolution time.
- Country-wise ticket distribution.
- Legal entity-wise ticket distribution.
- R&R versus Annual Leave issues.
- Root cause.
- Repeated incidents.
- Corrective and preventive actions.

The objective is to identify trends and reduce recurring support incidents.


 ** 9. Business Requirement Documents (BRDs)**

Every new absence requirement should be documented before configuration.

Recommended BRD sections:

1. Business objective.
2. Business background.
3. Current process.
4. Proposed process.
5. Country and legal entity.
6. Employee population.
7. Absence plan requirement.
8. Eligibility criteria.
9. Accrual calculation.
10. Probation and waiting period.
11. Carry-forward and ceiling.
12. Public holiday treatment.
13. Approval requirements.
14. Reporting requirements.
15. Security requirements.
16. Dependencies.
17. Assumptions.
18. Risks.
19. Test scenarios.
20. Business approval.


 ** 10. Testing Framework**

The repository supports:

- Functional testing.
- Configuration testing.
- Eligibility testing.
- Accrual testing.
- Proration testing.
- Balance reconciliation.
- Negative balance testing.
- Carry-forward testing.
- Forfeiture testing.
- Public holiday testing.
- Global transfer testing.
- Temporary assignment testing.
- R&R testing.
- Regression testing.
- SIT and UAT.

Each test case should include:

- Test case ID.
- Country.
- Legal entity.
- Employee category.
- Preconditions.
- Test steps.
- Expected result.
- Actual result.
- Evidence.
- Status.
- Defect reference.



  **11. Contribution Guidelines**

Contributions from Oracle Fusion consultants, HR professionals, testers and technical specialists are welcome.

Before submitting a contribution:

1. Identify the relevant documentation section.
2. Verify the business requirement.
3. Validate the Oracle configuration or calculation.
4. Include an example wherever possible.
5. Reference official Oracle documentation for release-specific information.
6. Reference official government or authoritative sources for country legislation.
7. Document assumptions and policy-specific rules.
8. Avoid confidential employee and client information.
9. Submit changes through a pull request.
10. Explain the functional impact of the change.

Country documentation contribution standard

Every country profile should include:

- Country name.
- Regional category.
- Applicable legal requirements.
- Company policy.
- Leave entitlement.
- Accrual methodology.
- Eligibility conditions.
- Public holidays.
- Carry-forward rules.
- R&R applicability.
- Oracle Fusion configuration.
- Testing scenarios.
- Source references.
- Last verified date.


   **12. Knowledge and Compliance Disclaimer**

This repository is an educational and professional knowledge-sharing resource.

It is not a substitute for legal advice, official employment legislation or an organization's approved HR policy.

Country-specific entitlements must be validated against current official sources before implementation.

Oracle Fusion configuration and feature availability may differ across quarterly releases and customer environments.

No confidential client information, employee personal information or production credentials should be committed to this public repository.



**Understand the policy. Design the configuration. Validate the calculation. Improve the process.**
