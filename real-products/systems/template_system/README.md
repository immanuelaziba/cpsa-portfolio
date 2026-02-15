# System: <Name>

**Status:** Active / Prototype / Improving  

---

## 1. Purpose
Why this system must exist.

---

## 2. Inputs & Outputs
**Inputs:**
- 

**Outputs:**
- 

---

## 3. Constraints
- Latency:
- Cost:
- Reliability:

---

## 4. Architecture Overview
Describe components and flow.

---

## 5. Governance Rules
Who can modify this system?
How changes are approved?

---

## 6. Failure Scenarios
What can break — and how it’s handled.


FILLED EXAMPLE (System)
# System: Event Ingestion Truth Layer

Status: Prototype  

## Purpose
Create a single source of truth for user activity events.

## Inputs
- App events
- Manual logs

## Outputs
- Normalized event records
- Analytics-ready data

## Constraints
Low cost, eventual consistency acceptable

## Architecture
Event intake → validation → storage → query layer

## Governance
Schema changes require review

## Failure Scenarios
Invalid payloads logged and discarded

