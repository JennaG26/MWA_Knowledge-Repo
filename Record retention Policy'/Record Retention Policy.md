---
title: "Knowledge Retention Program – Working Document"
owner: "Jenna Gruneich (EADA)"
sponsor: "James Blackwell (EADA)"
status: draft
version: "0.1"
last_updated: 2026-11-20
classification: "Business Confidential"
tags: [knowledge-retention, records-retention, knowledge-audit, change-log, governance]
---

# Knowledge Retention Program – Working Document

> Markdown copy of the Word working document in the "KA process" project. The Word document is the master; update both when the program changes.

**Owner:** Jenna Gruneich, Knowledge Analyst 1, Enterprise Architecture & Data Analytics (EADA)

**Status:** Draft v0.1, started November 20, 2026

**Sponsor and reviewer:** James Blackwell, Manager, EADA

This is a living working document for the Knowledge Retention Program. It records the decisions made so far, the company policies found, the proposed process for departments, and the open questions still to answer. Update the decision log and change history at the end each time something changes.

## Contents

- [1. Purpose and scope](#1-purpose-and-scope)
- [2. Decisions made so far](#2-decisions-made-so-far)
- [3. Roles](#3-roles)
- [4. How knowledge moves](#4-how-knowledge-moves)
- [5. Logs](#5-logs)
  - [Suggested Change Log fields](#suggested-change-log-fields)
- [6. Department helper (Cowork skill), version 1](#6-department-helper-cowork-skill-version-1)
- [7. Handling one-offs and exceptions](#7-handling-one-offs-and-exceptions)
- [8. Schedule](#8-schedule)
- [9. Company policies and sources found](#9-company-policies-and-sources-found)
  - [Minimum retention periods (company schedule 8c)](#minimum-retention-periods-company-schedule-8c)
  - [Existing record codes (EADA schedule)](#existing-record-codes-eada-schedule)
- [10. Gaps and risks](#10-gaps-and-risks)
- [11. Roadmap](#11-roadmap)
- [12. Checklists](#12-checklists)
  - [Program Admin](#program-admin)
  - [Department one-time setup](#department-one-time-setup)
  - [Department check-in](#department-check-in)
- [13. Open questions](#13-open-questions)
- [14. Decision log and change history](#14-decision-log-and-change-history)

## 1. Purpose and scope

The program gives Modern Woodmen one consistent way for departments to keep their knowledge current: retained records, audit results, process changes, definitions, ownership and policy updates. Departments find, sort, tag and log their own documents with a simple helper. Department heads or Knowledge Liaisons confirm changes to the Program Admin, who verifies and cleans approved content before it joins the company knowledge base and, later, the AI agent.

The program also supports the company's push to digitize paper records and reduce separate copies, so that each piece of knowledge has one trusted, central source.

| Area | In scope | Not in scope (for now) |
|----|----|----|
| Content | Process and SOP changes, definitions and glossary terms, retention changes, ownership changes, policy and regulatory updates, new and retired content | Setting legal retention periods (Records Management, Legal and Compliance own these) |
| Departments | Voluntary pilot departments | A required home-office mandate (expected later) |
| Platform | Azure DevOps and Databricks now; SharePoint and an AI agent later | Replacing OnBase or other systems of record |
| Actions | Find, log, tag, review, archive (keep for reference) | Permanently deleting records (needs Records Management or Legal approval) |

## 2. Decisions made so far

| # | Decision | Date |
|----|----|----|
| D1 | Participation is voluntary for now; a home-office mandate is expected once the process is proven. | 2026-11-20 |
| D2 | Anyone can contribute. Department heads or Knowledge Liaisons report changes and completed audits to the Program Admin. | 2026-11-20 |
| D3 | The Program Admin owns the verified "gold" layer and authenticates, verifies and cleans content before it is promoted. | 2026-11-20 |
| D4 | Knowledge should be maintained continuously, with at least one or two audits a year. | 2026-11-20 |
| D5 | All change types are tracked: process, definition, retention, ownership, policy or regulatory, and new or retired content. | 2026-11-20 |
| D6 | Content lives in Azure DevOps (Markdown) and Databricks (data) now, moving to SharePoint with an AI agent later. | 2026-11-20 |
| D7 | The department user experience must be very simple: users are entry level, not always comfortable with technology, and used to paper. | 2026-11-20 |

## 3. Roles

| Role | Who | Responsibilities |
|----|----|----|
| Program Admin | Jenna Gruneich | Owns the process, schedule, logs and gold data. Verifies submissions, keeps the Exceptions Register and reports status. |
| Department Head | Each participating department | Accountable for the department's knowledge. Signs off on check-ins and audits. |
| Knowledge Liaison | One named person per department | Handles day-to-day logging and reports changes and completed audits to the Program Admin. |
| Contributor | Any employee | Flags or suggests changes. Cannot publish. |
| Advisors | Records Management, Legal, Compliance, Imaging Services | Set retention periods and legal holds, approve disposal, and advise on scanning. |
| Sponsor | James Blackwell, then senior leadership | Backs the program and later the home-office mandate. |

## 4. How knowledge moves

Knowledge passes through three layers. Each layer has a clear owner, so users always know where an item stands.

| Layer | What it holds | Who approves |
|----|----|----|
| Inventory (raw) | Everything the helper finds, unchecked | No one yet |
| Department Knowledge Base | Items the department added as is, or edited and added, with tags and details | Department Head or Liaison |
| Gold (verified) | Items verified, cleaned and approved for the company knowledge base and AI agent | Program Admin |

An item's path is always simple to explain: Found, then Working Log, then Added, Edited or Ignored, then sent to the Program Admin, then Gold or Archive.

## 5. Logs

Users only need to know four of these logs: Working, Needs Review, Archive and Change.

| Log | What goes in it | Who uses it |
|----|----|----|
| Working Log | New items waiting for a decision: Add as is, Edit and add, or Ignore | Departments |
| Needs Review Log | Duplicates, repeated items and conflicts; each becomes an audit to-do | Departments, then the Program Admin |
| Archive Log | Ignored or outdated items kept for reference. Archive never means deleted. | Departments (view only) |
| Change Log | Every change: what, who, when, change type and reason | Everyone views; the Program Admin manages |
| Exceptions Register | Department-specific rules and one-offs (see section 7) | Program Admin and advisors |
| Audit Sign-off Record | Proof that each department completed its check-in or audit | Department Heads and the Program Admin |

### Suggested Change Log fields

| Field | Example |
|----|----|
| Change ID | CHG-0001 |
| Date logged | 2026-12-01 |
| Department | Underwriting |
| Item affected | Medical requirements procedure |
| Change type | Process, Definition, Retention, Ownership, Policy or Regulatory, New, Retired |
| What changed | Plain-language summary |
| Why | Reason or source (policy, regulation, system change) |
| Submitted by | Name |
| Approved by (department) | Department Head or Liaison |
| Verified by (gold) | Program Admin |
| Status | Logged, Approved, Verified, Archived |

## 6. Department helper (Cowork skill), version 1

The helper is the main way departments interact with the program. It answers plain-language requests and always explains what it is doing.

| What the user says | What the helper does |
|----|----|
| "Find my department's documents" | Searches one location or more widely and builds a working list |
| "What needs my attention?" | Shows Needs Review items, Working Log decisions and what is due |
| "Add, edit or ignore this" | Records the decision, moves the item and writes a Change Log entry |
| "Tag this" | Suggests tags and details from the approved vocabulary; the user confirms |
| "I need to report a change" | Asks four or five simple questions and logs the change |
| "Pull my audit" | Builds an audit from the Change Log: recent changes, overdue items, open to-dos, items with no owner |
| "What are you doing?" or "Where did my document go?" | Explains in two or three plain sentences and shows the item's path |

The helper follows these safety rules: it never deletes anything, asks before acting, works in small batches, checks the Exceptions Register before suggesting Archive, and always offers the next normal step.

## 7. Handling one-offs and exceptions

The program keeps one standard process and records each exception in the Exceptions Register instead of changing the process for one department. The helper reads the register and warns users when a rule applies, for example: "This item is under a legal hold. It can't be archived. Ask Jenna."

| Register field | Description |
|----|----|
| Exception type | Legal hold, state-specific rule, special retention period, confidential or member data, regulatory requirement, department-specific approval step |
| Applies to | Department, document type or tag |
| Rule | What is different, in one sentence |
| Authority | The policy or law, and who approved it |
| Review date | When the exception is checked again |

Underwriting's existing retention note is a good example of the one-offs to expect: about 25 report-level rules ranging from six months to five years plus the current year.

## 8. Schedule

| When | What | Who |
|----|----|----|
| When something changes | Log the change within about two weeks | Contributor or Liaison |
| Monthly (about 5 minutes) | Clear Working Log decisions | Liaison |
| Spring check-in (light) | Pull the audit, clear Needs Review, confirm owners, sign off | Liaison and Department Head |
| Fall full audit | Spring steps plus retention review, archive review, tag cleanup and exception review | Department Head, Liaison and Program Admin |
| Ongoing | Verify submissions and promote them to gold | Program Admin |

## 9. Company policies and sources found

These sources were found on company SharePoint sites and in the Employee Handbook on November 20, 2026. Several are old, so confirm whether each is current before relying on it.

| Source | Location | Date | What it covers |
|----|----|----|----|
| 8c. Minimum Record Retention Schedule by Document Type | Disaster Recovery & Business Continuity site (2016–17 Illinois audit folder) | Created 2006 | Company-wide minimum retention periods by record type; disposal needs Illinois Department of Insurance approval |
| EADA Records Retention Schedule | EADA team site | Revised April 2025 | Department schedule template with record codes; contact James Blackwell |
| Project Document Retention Policy | EPMO site | Last updated April 2024 | Retained project documents are kept 5 years and moved to Adobe Workfront at project close; Azure DevOps has no retention policy |
| Records Retention (Underwriting) | Underwriting site | 2014 | Department one-offs for reports and lists |
| Updating and Archiving Procedures | Departments site (Processing & Life Benefits) | 2022 | Minor versus major change process with an Archive library |
| OnBase Document Type Retention Configuration Report | IT site | December 2023 | 822 of 930 imaging document types have no retention period set; 66 have 1 to 15 years |
| Ereports Retention | IT site | 2019 | Electronic report retention from 7 days to permanent; expired reports are gone for good |
| Employee Handbook: Confidentiality, Privacy and Information Security | Employee Handbook | Effective January 2025 | Need-to-know access, secure confidential information, shred paper, avoid paper for remote work |

### Minimum retention periods (company schedule 8c)

| Record type | Minimum retention |
|----|----|
| Member certificate records (applications, premiums, loans, underwriting, claims) | Duration of the relationship plus 6 years |
| Financial and business records | Later of the most recent NAIC market conduct exam or 7 years |
| Market conduct records | Later of the most recent NAIC market conduct exam or 7 years |
| Tax and unclaimed property records | 12 years |
| CPA audits, Board records, By-Laws, litigation | Permanent |
| Policy form records | Current plus 7 years |
| Complaint records | 7 years from final resolution, or the next insurance department exam if later |
| Advertising | Current plus 4 years from last use, or the next insurance department exam if later |
| Agent personal records | Current plus 4 years |
| HR records | Employment plus 3, 4 or 6 years depending on the record |

### Existing record codes (EADA schedule)

The program will reuse these codes rather than create new ones, because departments may already know them.

| Code | Record type                 | Suggested retention           |
|----------|---------------------------------|-----------------------------------|
| VR       | Vital Record                    | Per the Records Management Policy |
| LTS      | Long Term Supporting Documents  | 1 year to manager's discretion    |
| STS      | Short Term Supporting Documents | 1 day to less than 1 year         |
| MR       | Managerial Reports and Tools    | Manager's discretion              |
| NVR      | Non-vital Historical Records    | Manager's discretion              |

Frequency values in the same template are Daily, Weekly, Monthly, Quarterly, Annually, As Needed and Obsolete.

## 10. Gaps and risks

| Gap or risk | Why it matters | Next step |
|----|----|----|
| No current company Records Management Policy found | The EADA schedule refers to it for Vital Records | Ask Legal, Compliance or the National Secretary's Office |
| The company retention schedule may be outdated | It was created in 2006 and is filed with a 2016–17 audit | Confirm the current version with Records Management or Legal |
| Most imaging document types have no retention period | Scanned records may be kept forever or deleted with no rule | Review with Imaging Services and IT |
| No legal-hold procedure found | Archived or disposed items could break a hold | Identify the legal-hold owner |
| Archive could be mistaken for deletion | Users may fear losing documents or delete them wrongly | State "Archive is not deletion" in every guide |
| Access limits | The helper only sees what the person running it can see | Run company-wide scans with an admin account |
| Personal and member data | PII must stay out of the knowledge base and AI agent | Add a sensitivity check before gold |
| Paper-oriented users | Adoption may stall | Offer a "request a scan" path and accept paper sign-off in the pilot |

## 11. Roadmap

| Phase | Focus | Key outputs | Status |
|----|----|----|----|
| 0\. Foundation | Confirm policies and retention periods, finish domains and tags, set up the logs and Exceptions Register | One-page Knowledge Retention Policy, log templates | In progress |
| 1\. Pilot | One or two willing departments, likely Underwriting with Imaging Services | First department knowledge base, lessons learned | Not started |
| 2\. Helper v1 | Build and test the department helper with pilot users | Working helper, quick-start guide | Not started |
| 3\. Expand | Add departments one at a time | Department roster, completed audits | Not started |
| 4\. SharePoint and AI agent | Move the user side to SharePoint; gold content feeds the agent | Central single source | Not started |
| 5\. Home-office policy | Make the program required with leadership backing | Approved policy and annual cycle | Not started |

## 12. Checklists

### Program Admin

- [ ] Request the current Records Management Policy and company retention schedule from Legal or Compliance
- [ ] Meet Imaging Services (Lori Bodkin, Kim Farrell, Kasi Harmsen) about scanning, retention and paper disposal
- [ ] Identify the legal-hold owner and process
- [ ] Write a one-page Knowledge Retention Policy in plain language
- [ ] Set up the six logs and the Exceptions Register
- [ ] Align retention codes with the existing VR, LTS, STS, MR and NVR codes
- [ ] Define what "verified for gold" means: accurate, current, owned, tagged, no PII, not a duplicate
- [ ] Choose pilot departments and meet their heads
- [ ] Monthly: verify submissions, promote to gold, check overdue items
- [ ] Twice a year: send audit reminders, collect sign-offs, report status to James Blackwell

### Department one-time setup

- [ ] Name a Knowledge Liaison
- [ ] Fill in or update the department Record Retention Schedule using the EADA template
- [ ] List where documents live: shared drives, Teams, email, OnBase, paper
- [ ] Tell the Program Admin about special rules: holds, state rules, confidential items
- [ ] Run "Find my department's documents" and work through the Working Log

### Department check-in

- [ ] Pull your audit
- [ ] Clear the Needs Review items
- [ ] Confirm every item has an owner
- [ ] Log any changes not yet reported
- [ ] Department Head signs off and sends the audit to the Program Admin

## 13. Open questions

| # | Question | Who can answer | Status |
|----|----|----|----|
| Q1 | Is there a current company Records Management Policy, and who owns it? | Legal, Compliance, National Secretary's Office | Open |
| Q2 | Is schedule 8c still the official company retention schedule? | Records Management, Legal | Open |
| Q3 | Which departments will pilot first? | Jenna Gruneich, James Blackwell | Open |
| Q4 | Where do the logs live during the pilot: a SharePoint list feeding DevOps and Databricks, or DevOps directly? | Jenna Gruneich | Open |
| Q5 | Is the Knowledge Liaison role optional or expected? | James Blackwell | Open |
| Q6 | What happens to paper after scanning, and who approves its destruction? | Imaging Services, Records Management | Open |
| Q7 | Who owns legal holds? | Legal | Open |

## 14. Decision log and change history

| Version | Date | Change | By |
|----|----|----|----|
| 0.1 | 2026-11-20 | Working document created from program scoping and the company policy search | Jenna Gruneich |
