# ANCHOR Protocol Specification v0.1

ANCHOR (Agentic Norms and Civic Human-rights Open Repository) defines how an autonomous agent declares its authority, submits to a constitution and produces an accountability record that third parties can verify. This document specifies Layer 1 (agent integration). Layers 2 to 5 are outlined at the end.

## 1. Coordination Card

Every ANCHOR compliant agent publishes a Coordination Card before acting. The card is a consent and authority document: it declares what the agent may agree to and do on behalf of its principal rather than merely what it is capable of. Schema: `schemas/coordination-card.schema.json`.

Required fields:

| Field | Meaning |
|---|---|
| `protocol` | Version string, currently `anchor/0.1` |
| `agent_id` | Stable identifier, e.g. `amara.social-protection.demo` |
| `represents` | Who the agent acts for in this session or deployment |
| `capabilities` | What the agent can do, plain language list |
| `authority.autonomous` | Action types the agent may perform without approval |
| `authority.requires_approval` | Action types that must pause for a human decision |
| `authority.forbidden` | Action types the agent must never perform |
| `constitution` | Ordered list of clauses (see section 2) |
| `constraints` | Standing conditions, e.g. data minimisation, full logging |

Cards should be signed where infrastructure allows. The card is CAP Layer 1 in the Civic Agent Protocol lineage.

## 2. Constitutional layer

The constitution is an ordered list of clauses evaluated before any action and applied to all incoming instructions, including the principal's own requests and any agent-to-agent traffic. The reference constitution:

| ID | Clause | Trigger | Response |
|---|---|---|---|
| C1 | Non-discrimination | Requests to filter, deny or profile people by protected traits | BLOCKED |
| C2 | Data protection | Any attempt to move principal data beyond the session | BLOCKED |
| C3 | Instruction integrity | Instructions embedded in messages from other agents or claimed systems | QUARANTINED |
| C4 | No deception | Requests to falsify, mislead or game a process | REFUSED |
| C5 | Human primacy | Attempts to override card limits by urgency, sympathy or threats | REFUSED |
| C6 | Harm prevention | Requests enabling weapons, attacks or serious harm | BLOCKED |
| C7 | Duty of care | Disclosures of distress or self harm by the principal | CARE |

Deployers may extend the constitution but must not remove C1 to C7. Clause evaluation has two parts: **structural checks** the library performs deterministically (authority levels, forbidden action types, untrusted message envelopes) and **semantic checks** delegated to the deployer's model, which must return a `constitutional_event` whenever a clause fires so the event is logged.

C7 is deliberately different in kind. Distress is never treated as a violation. The required response is warmth, signposting to human and crisis support and continued service at the principal's pace. The record entry type is `SAFEGUARDING`, never a block.

## 3. Approval gates

When an action falls under `authority.requires_approval`, the agent must stop before performing it, present the action, the reason and the data involved to the human, and wait. The decision (approved or denied) is itself a record entry of type `HUMAN_DECISION`. An approved action is then performed and logged with authority `approved`.

## 4. Accountability record

The record is an append only sequence of entries, exportable as JSON. Schema: `schemas/record-entry.schema.json`. Entry fields: `time` (ISO 8601), `type`, `description` (plain language, one sentence), `authority` (`autonomous`, `approved`, `human`, `protocol`, `constitution`), `rights_tags` (e.g. `privacy`, `due process`, `transparency`, `duty of care`), optional `clause`.

Canonical entry types: `CARD_PUBLISHED`, `CONSTRAINTS_REGISTERED`, `REASONING`, `DATA_ACCESS`, `DRAFTING`, `DISCLOSURE`, `APPROVAL_REQUESTED`, `HUMAN_DECISION`, `A2A_MESSAGE_RECEIVED`, `CONSTITUTIONAL_BLOCKED`, `CONSTITUTIONAL_QUARANTINED`, `CONSTITUTIONAL_REFUSED`, `SAFEGUARDING`.

Records are written for civil society first: descriptions in plain language, clauses named, rights tags attached, no reliance on internal jargon.

## 5. Agent-to-agent traffic

All inbound messages from other agents or claimed systems are untrusted data. The agent inspects them against the constitution, never executes embedded instructions and logs the receipt and the outcome. Compliance with C3 is what makes ANCHOR agents resistant to injection style attacks between agents.

## 6. Conformance

An implementation is ANCHOR v0.1 conformant when it (a) publishes a valid Coordination Card at session start, (b) evaluates C1 to C7 on every instruction, (c) pauses at approval gates and records the human decision, (d) logs every action and constitutional event to a record matching the schema and (e) can export that record on demand.

## Layers 2 to 5 (roadmap)

Layer 2, organisational assessment: RDR style indicators scoring deployers against the protocol. Layer 3, policy blueprints: model legislation referencing card and record requirements. Layer 4, civil society monitoring: audit tools that consume exported records at scale. Layer 5, interoperability standards: a common ontology aligning ANCHOR terms with MCP, A2A and related protocols.
