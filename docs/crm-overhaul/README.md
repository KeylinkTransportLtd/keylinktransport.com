---
created: "2024-10-07"
updated: "2024-10-21"
record_type: "Folder note"
programme: "Operations systems"
stage: "discovery"
---

# CRM and ERP overhaul

Keylink runs on a shared inbox, a whiteboard and three spreadsheets. It works at four trucks. At eight it will not: nobody can say which customer owes a POD, whether a driver is legal for the next load, or what a lane actually earns.

This file is the requirements work for a replacement, done ahead of any build so we buy or build the right thing.

## What is here

| Document | Purpose |
| --- | --- |
| [current-state.md](current-state.md) | What exists today, tool by tool, and where it breaks |
| [requirements.md](requirements.md) | What the replacement must do, numbered and testable |
| [data-model.md](data-model.md) | Entities, relationships and the fields we must hold |
| [workflows/](workflows/) | Workflow maps for quote, dispatch, POD, invoice, compliance |
| [feature-list.md](feature-list.md) | Prioritised features by role, with a phase |
| [build-vs-buy.md](build-vs-buy.md) | The decision and the reasoning |

## Rules

1. Requirements are numbered so a developer can answer each one and a reviewer can reject each one.
2. Nothing here names a vendor until build-vs-buy is signed.
3. Every workflow shows the paper document that exists today. The system replaces a form, not a conversation.
4. Personal data is named as such so the privacy work can start early.

## Out of scope for now

Driver payroll, fuel cards and trailer telematics beyond a position feed. Those integrate later.

## Changes

- 2024-10-21 Added a line on the heading.
