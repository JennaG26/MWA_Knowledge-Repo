---
title: "Field Vitals Knowledge Base"
document_type: "controlled_business_vocabulary"
domain: "Field workforce reporting"
organization: "Modern Woodmen of America"
audience: ["Databricks", "Genie One", "knowledge management", "analytics"]
status: "working draft based on Field Vitals emails 1-3"
source_scope: ["Field Vitals Email 1 - FR headcount", "Field Vitals Email 2 - New FR Hire Definition", "Field Vitals Email 3 - FR Retention Definition"]
last_updated: "2026-12-02"
---

# Field Vitals Knowledge Base

## Purpose

This controlled vocabulary standardizes the Field Vitals terms used for FR headcount, new FR hires, and retention. It is structured for human reference and machine retrieval in Databricks. Each entry is self-contained so a retrieval system can return a useful definition without requiring the surrounding document.

## Interpretation and governance

- **Approved/current rules:** B2 is the approved FR headcount method. Option B is the preferred retained-population rule. The 30-day rule connects termination reversal, new-hire treatment, retention, and service length.
- **Acronyms:** FR, AFR, MP, RD, and DA are intentionally not expanded because the source emails do not establish their official full names.
- **Metric caution:** Monthly, yearly, anniversary-based, LIMRA-style, and projected retention answer different questions and must not be treated as interchangeable.
- **Source hierarchy:** Later replies and recorded decisions supersede an earlier proposal when the thread explicitly changes the rule.

## Canonical business rules

1. **FR headcount:** Use B2 and effective dates. Each month flows into the next.
2. **New FR hire:** Count qualifying entries and re-entries to FR. Do not count an internal MP/RD-to-FR move.
3. **Return threshold:** Within 30 days is a reinstatement/reversed termination. More than 30 days is a restart.
4. **Retention status:** Under Option B, FR, MP, and RD count as retained.
5. **Service clock:** Use the latest qualifying FR hire date, except a reversal within 30 days preserves continuous service.
6. **Regional analysis:** Assign the person to the region at the start of the period and compare actual retention with experience-adjusted expected retention.

## Definitions

### Field Vitals

- **Concept type:** Reporting framework
- **Definition:** A reporting framework that brings key field workforce metrics into one place and applies consistent business rules so teams calculate and interpret the measures the same way. Core measures covered here are FR headcount, new FR hires, and FR retention.
- **Related concepts:** FR Headcount; New FR Hire; FR Retention
- **Source scope:** Emails 1-3

### FR Headcount

- **Concept type:** Business metric
- **Definition:** The official monthly count of representatives classified as FR under the approved B2 methodology. It excludes Regional Directors, Managing Partners, District Agents, AFRs, and people who have left through termination, void, or retirement.
- **Related concepts:** B2 FR Headcount; Effective Date; Monthly FR Headcount Continuity
- **Source scope:** Email 1

### B2 FR Headcount

- **Concept type:** Calculation rule
- **Definition:** The approved monthly FR headcount method. Start with the prior month population, apply people becoming or ceasing to be FRs during the month, remove terminations effective during the month, and remove FRs whose rank changes at the start of the next month. The resulting population flows forward as the base for the next month.
- **Related concepts:** FR Headcount; FR Rank Change; FR Termination
- **Source scope:** Email 1

### Monthly FR Headcount Continuity

- **Concept type:** Business rule
- **Definition:** The principle that each month's final B2 population becomes the starting population for the next month before the next month's additions are applied. Monthly headcount is therefore a continuous population, not an independently calculated snapshot.
- **Related concepts:** B2 FR Headcount
- **Source scope:** Email 1

### FR Rank Change

- **Concept type:** Lifecycle event
- **Definition:** A change that causes a person to enter or leave the FR population, including promotion, demotion, or movement between FR and another field rank. Most rank changes take effect on the first day of a month.
- **Related concepts:** FR Headcount; New FR Hire
- **Source scope:** Email 1

### FR Termination

- **Concept type:** Lifecycle event
- **Definition:** The ending of an FR contract. For Field Vitals reporting, a termination is assigned using its effective date and can occur at any point during a month.
- **Related concepts:** Effective Date; 30-Day Reversal Rule
- **Source scope:** Email 1

### Effective Date

- **Concept type:** Data rule
- **Definition:** The date on which a workforce transaction is treated as occurring for reporting purposes. Field Vitals uses the effective date rather than the date the transaction was entered into the system.
- **Related concepts:** Late Keying; FR Headcount Restatement
- **Source scope:** Email 1

### Late Keying

- **Concept type:** Data quality condition
- **Definition:** A personnel transaction entered into the system after its effective date. Late keying can change a previously calculated monthly result when the effective date belongs to an earlier reporting period.
- **Related concepts:** Effective Date; FR Headcount Restatement
- **Source scope:** Email 1

### FR Headcount Restatement

- **Concept type:** Data quality outcome
- **Definition:** A revision to a previously calculated monthly FR headcount caused by late-entered or backdated information whose effective date falls within the earlier reporting period.
- **Related concepts:** Late Keying; Effective Date
- **Source scope:** Email 1

### New FR Hire

- **Concept type:** Business metric
- **Definition:** A person who enters or re-enters the FR role through a qualifying event: direct hire as FR, AFR to FR, District Agent to FR, return from District Agent to FR, eligible return to the company as FR after more than 30 days, or a former MP/RD who left and later recontracts as FR. An internal MP/RD to FR move without leaving is not a new FR hire.
- **Related concepts:** FR Hire Date; Reinstatement; Restart; Recontracting
- **Source scope:** Email 2

### FR Hire Date

- **Concept type:** Date attribute
- **Definition:** The FR contract date used to assign a new FR hire to a reporting month. Because FR contracts begin on the first day of a month, a contract dated July 1 counts as a July hire.
- **Related concepts:** New FR Hire
- **Source scope:** Email 2

### Direct FR Hire

- **Concept type:** Hire pathway
- **Definition:** A person hired directly into the FR role rather than entering FR from another field rank.
- **Related concepts:** New FR Hire
- **Source scope:** Email 2

### AFR-to-FR Hire

- **Concept type:** Hire pathway
- **Definition:** A person who moves from AFR to FR. The transition counts as a new FR hire in the month of the FR contract date.
- **Related concepts:** New FR Hire; FR Hire Date
- **Source scope:** Email 2

### District Agent-to-FR Hire

- **Concept type:** Hire pathway
- **Definition:** A person who moves from District Agent to FR. The transition counts as a new FR hire.
- **Related concepts:** New FR Hire
- **Source scope:** Email 2

### FR to District Agent to FR Return

- **Concept type:** Hire pathway
- **Definition:** A sequence in which an FR moves to District Agent and later becomes an FR again. Each qualifying transition back to FR is counted as another new FR hire.
- **Related concepts:** New FR Hire; District Agent-to-FR Hire
- **Source scope:** Email 2

### Reinstatement

- **Concept type:** Lifecycle status
- **Definition:** A return to the company within 30 days of leaving. The separation is treated as though it did not occur, so the return is not a new FR hire and service remains continuous.
- **Related concepts:** 30-Day Reversal Rule; Reversed Termination
- **Source scope:** Emails 2-3

### Restart

- **Concept type:** Lifecycle status
- **Definition:** A return to the company more than 30 days after leaving. The person is treated as having left and may qualify as a new FR hire. Under the preferred service-clock rule, FR length of service begins again.
- **Related concepts:** New FR Hire; Restart Clock; 30-Day Reversal Rule
- **Source scope:** Emails 2-3

### Reversed Termination

- **Concept type:** Business rule
- **Definition:** The treatment applied when a person returns within 30 days of leaving. The termination is treated as reversed, the return is not counted as a new FR hire, and the original FR start date continues.
- **Related concepts:** Reinstatement; 30-Day Reversal Rule
- **Source scope:** Emails 2-3

### Recontracting

- **Concept type:** Lifecycle event
- **Definition:** The return of a former field representative under a new FR contract after leaving the company. Recontracting can qualify as a new FR hire and is distinct from an internal step down.
- **Related concepts:** New FR Hire
- **Source scope:** Email 2

### Internal MP/RD-to-FR Move

- **Concept type:** Excluded hire pathway
- **Definition:** A current MP or RD who moves to FR without leaving the company. This internal step down does not count as a new FR hire.
- **Related concepts:** New FR Hire; Recontracting
- **Source scope:** Email 2

### Former MP/RD Returning as FR

- **Concept type:** Hire pathway
- **Definition:** A former MP or RD who left the company and later returns under an FR contract. The return counts as a new FR hire because it requires recontracting and is not an internal step down.
- **Related concepts:** New FR Hire; Recontracting
- **Source scope:** Email 2

### FR Hire Source System

- **Concept type:** Data source
- **Definition:** Agent system history, the authoritative source used to calculate new FR hires and FR headcount.
- **Related concepts:** FR Headcount; New FR Hire
- **Source scope:** Email 2

### FR Retention

- **Concept type:** Business metric
- **Definition:** The percentage of a defined starting FR population that remains in a qualifying retained role after a specified period. Field Vitals distinguishes monthly, yearly, anniversary-based, LIMRA-style, and projected retention because they answer different questions.
- **Related concepts:** Retained / Still Here; Monthly Retention; Yearly Retention
- **Source scope:** Email 3

### Retained / Still Here

- **Concept type:** Classification rule
- **Definition:** Under preferred Option B, an FR is retained if the person remains an FR or becomes an MP or RD. A move to District Agent, retirement as a Retired FR, termination, or departure is not retained.
- **Related concepts:** Option B Retention Population; FR Retention
- **Source scope:** Email 3

### Option B Retention Population

- **Concept type:** Population rule
- **Definition:** The preferred retention population. FR, MP, and RD statuses count as still here; District Agent, Retired FR, terminated, and departed statuses do not. This preserves promotion into full-time field leadership as retention.
- **Related concepts:** Retained / Still Here
- **Source scope:** Email 3

### Monthly Retention

- **Concept type:** Business metric
- **Definition:** The percentage of FRs in a monthly starting population who are still in a qualifying retained role in the following month. It measures approximately one month of survival and should not be directly compared with annual retention.
- **Related concepts:** FR Retention; Option B Retention Population
- **Source scope:** Email 3

### Yearly Retention

- **Concept type:** Business metric
- **Definition:** The percentage of FRs in a defined starting population who remain in a qualifying retained role one year later.
- **Related concepts:** FR Retention; Option B Retention Population
- **Source scope:** Email 3

### New FR Anniversary Retention

- **Concept type:** Business metric
- **Definition:** An anniversary-based method that follows each new FR from the individual FR hire date and evaluates retention on that person's actual service anniversary. Every person is measured across the same elapsed service period.
- **Related concepts:** FR Hire Date; Retention Cohort
- **Source scope:** Email 3

### LIMRA-Style Retention

- **Concept type:** Benchmark metric
- **Definition:** A calendar-year cohort method in which everyone hired during the year forms a class and is evaluated at a common later date. It supports industry comparison, but members of the class have different elapsed service periods. Promotion to MP or RD counts as retained under the described approach.
- **Related concepts:** Hiring Class; Industry-Benchmark Retention
- **Source scope:** Email 3

### Hiring Class

- **Concept type:** Cohort
- **Definition:** All new FRs whose FR hire dates fall within the same calendar year and who are evaluated together for LIMRA-style retention.
- **Related concepts:** LIMRA-Style Retention; Retention Cohort
- **Source scope:** Email 3

### Headline Retention

- **Concept type:** Reporting designation
- **Definition:** The primary retention measure used to communicate overall performance. The preference in Email 3 is LIMRA-style retention for the official industry benchmark, with anniversary-based and other measures retained as supporting internal diagnostics.
- **Related concepts:** LIMRA-Style Retention; New FR Anniversary Retention
- **Source scope:** Email 3

### Industry-Benchmark Retention

- **Concept type:** Benchmark metric
- **Definition:** A retention calculation maintained using an external industry-compatible methodology so organizational results can be compared on a like-for-like basis. The selected approach is LIMRA-style retention.
- **Related concepts:** Headline Retention; LIMRA-Style Retention
- **Source scope:** Email 3

### Retention Cohort

- **Concept type:** Population concept
- **Definition:** The defined group of people whose continued presence is tracked over a specified period. A cohort may be a monthly list, an annual starting list, a calendar-year hiring class, or new FRs grouped by hire date.
- **Related concepts:** FR Retention; Hiring Class
- **Source scope:** Email 3

### Length of Service

- **Concept type:** Time attribute
- **Definition:** The amount of time accumulated as an FR for assignment to a retention service-year group. Prior time as AFR or District Agent is not included unless a future rule explicitly changes this treatment.
- **Related concepts:** Restart Clock; Year 1; Retention by Length of Service
- **Source scope:** Email 3

### Restart Clock

- **Concept type:** Calculation rule
- **Definition:** The preferred length-of-service method. When a person leaves and later returns as a qualifying new FR hire after more than 30 days, the FR service clock begins again. A separation covered by the 30-day reversal rule does not restart the clock.
- **Related concepts:** Length of Service; Restart; 30-Day Reversal Rule
- **Source scope:** Email 3

### Year 1

- **Concept type:** Service interval
- **Definition:** An FR's first 12 months of FR service under the applicable service clock. The next 12 months are Year 2. Year 1 is preferred over the older label Year 0.
- **Related concepts:** Length of Service; Restart Clock
- **Source scope:** Email 3

### Retention by Length of Service

- **Concept type:** Analytical segmentation
- **Definition:** Retention grouped by the FR's service interval at the start of the measurement period, such as Year 1, Year 2, Year 3, Year 4, and Year 5 and over.
- **Related concepts:** Length of Service; FR Retention
- **Source scope:** Email 3

### Projected Retention

- **Concept type:** Forecast metric
- **Definition:** An estimate of how many FRs in the current population are expected to remain in qualifying retained roles over the next 12 months before actual one-year results are available.
- **Related concepts:** Experience-Adjusted Projected Retention
- **Source scope:** Email 3

### Experience-Adjusted Projected Retention

- **Concept type:** Forecast method
- **Definition:** A projection method that applies different monthly retention rates by length-of-service group and moves each FR into the next experience group as service increases. Suggested groups are months 1-3, 4-6, 7-12, and Years 2, 3, 4, and 5 or more.
- **Related concepts:** Projected Retention; Length of Service
- **Source scope:** Email 3

### Regional Retention

- **Concept type:** Business metric
- **Definition:** Retention for FRs assigned to a region at the beginning of the measurement period. A later transfer to another region is not a retention loss for the starting region.
- **Related concepts:** Expected Regional Retention; Actual vs. Expected Regional Retention
- **Source scope:** Email 3

### Expected Regional Retention

- **Concept type:** Benchmark metric
- **Definition:** The retention a region would be expected to achieve based on its mix of new and experienced FRs and company-wide retention rates for those service groups.
- **Related concepts:** Regional Retention; Length of Service
- **Source scope:** Email 3

### Actual vs. Expected Regional Retention

- **Concept type:** Comparison method
- **Definition:** A regional evaluation that compares actual retention with the result expected from the region's experience mix. Regions with fewer than 10 FRs are flagged because one outcome can materially change the percentage.
- **Related concepts:** Regional Retention; Expected Regional Retention
- **Source scope:** Email 3

### 30-Day Reversal Rule

- **Concept type:** Cross-metric business rule
- **Definition:** If an FR is terminated and active again within 30 days, treat the person as though they never left: no retention loss, no new FR hire, and no service-clock restart. An absence longer than 30 days is a departure; a qualifying return is a new FR hire and restarts service under the preferred clock.
- **Related concepts:** Reinstatement; Restart; Reversed Termination; Restart Clock
- **Source scope:** Emails 2-3

## Machine-retrieval notes

Recommended ingestion unit: one definition heading and its four metadata bullets per chunk. Preserve headings and YAML front matter. Suggested Databricks columns after parsing are `term`, `concept_type`, `definition`, `related_concepts`, `source_scope`, `status`, and `last_updated`.

## Source note

Definitions were derived from the three selected Field Vitals email threads. Numerical examples were intentionally minimized so this file remains a durable vocabulary rather than a time-specific report. Confirm future rule changes with the designated business owner before marking this content as final or certified.
