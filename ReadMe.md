# Knowledge Base Starter Kit

Version 0.1 — early concept, intended to be edited as decisions are made.

## Workbook Guide

| Section | Details |
| --- | --- |
| **Purpose** | Starter kit for building an organized, interrelated knowledge base whose metadata and tags can later feed an AI agent. |
| **How to use** | Work through the Roadmap sheet in order. Each step has a matching sheet where you record decisions. Change a row's status from `Proposed` to `Approved` once stakeholders agree. |
| **Roadmap** | The next steps, with an owner, status, and target date for each. |
| **Domains** | Draft hierarchy: Domain > Topic > Subtopic. The domains and topics listed are illustrative examples to validate with stakeholders, not a confirmed structure. |
| **Metadata Fields** | Every field each knowledge item carries, whether it is required, its allowed values, and how the AI agent will use it. |
| **Tag Vocabulary** | Controlled tag lists (facets) with synonyms and definitions. Only approved tags should be used on items. |
| **Relationships** | Typed links between items (part of, depends on, supersedes, and so on) that make the knowledge base interrelational. |
| **Templates** | Section-by-section outline for each knowledge item type. Start with Process/SOP, FAQ, and Glossary Term. |
| **Knowledge Register** | The pilot inventory: one row per knowledge item, using the metadata fields. The first three rows are samples to show how it is filled in; replace or delete them. |
| **Rule of thumb** | One idea per item, at most four hierarchy levels, tags only from the approved lists, and every item has an owner and a review date. |
| **Calculated column** | `Next Review Date` in the Knowledge Register is calculated from `Last Reviewed` plus `Review Cycle (months)`. Do not type over it. |
| **Guidelines Outline** | Section-by-section outline and draft abstract for a how-to guide on adding and maintaining the knowledge base. Each section lists the rules or decisions to write down. |
| **Maintenance Matrix** | Who keeps each knowledge area current: owner, contributor, reviewer, approver, tasks, review triggers, and next review date (calculated). The first two rows are samples. |
| **Template Sources** | The web and Microsoft 365 sources the guidelines outline is adapted from, with links. |
| **Platform Mapping** | How each metadata field is written in a Markdown file's front matter (YAML), where it lands in Databricks, who sets it, and what the pipeline checks. |
| **Repo Structure** | Folder layout for the Azure DevOps knowledge repo: content, templates, controlled vocabularies, pipelines, and Databricks jobs. |
| **Retention Schedule** | Draft retention framework for knowledge items, versions, audit evidence, and AI-derived data. Retention periods are left blank on purpose until Records Management / Legal confirm them. |
| **Audit Schedule** | Recurring checks (monthly to annual) that keep the knowledge base accurate, owned, well-tagged, and safe for the AI agent. `Next Due` is calculated once you enter `Last Completed`. |
