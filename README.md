<div align="center">

# ⚓ ANCHOR

**Agentic Norms and Civic Human-rights Open Repository**

*Open, machine readable, human rights grounded protocols for autonomous AI agents — paired with accountability records that let civil society and regulators verify that governance commitments are actually upheld.*

[![Protocol](https://img.shields.io/badge/protocol-anchor%2F0.1-1f6feb)](spec/PROTOCOL.md)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen)](src/anchor.js)
[![Status](https://img.shields.io/badge/status-v0.1%20draft-orange)](#status)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-blueviolet)](#contributing)

**[▶ Try the live demo](https://kriziadelgado88.github.io/anchor/examples/cap-live-demo.html)** · [Read the spec](spec/PROTOCOL.md) · [Run the quickstart](#quickstart)

</div>

---

> **MCP gives agents tools. A2A gives agents messaging. Nothing gives agents a _constitution_ that others can inspect and verify. ANCHOR fills that gap.**

Autonomous agents are starting to act for real people — claiming benefits, navigating bureaucracies, talking to other agents. Today they do it as black boxes. ANCHOR makes an agent declare, up front and in machine-readable form, **who it represents, what it may do, what it must never do, and under what rights-grounded rules** — then produces a plain-language record any auditor can read to check it kept its word.

## Contents

- [What deploying ANCHOR gives your agent](#what-deploying-anchor-gives-your-agent)
- [The constitution](#the-constitution)
- [Quickstart](#quickstart)
- [What the quickstart prints](#what-the-quickstart-prints)
- [Repository layout](#repository-layout)
- [Design principles](#design-principles)
- [Roadmap: the five layers](#roadmap-the-five-layers)
- [Status](#status) · [Contributing](#contributing) · [License](#license)

## What deploying ANCHOR gives your agent

1. **A Coordination Card** — a signed, machine readable declaration of who the agent represents, what it may do autonomously, what requires human approval and what is forbidden. A *consent and authority* document rather than a capability document.
2. **A constitutional layer** — rights grounded clauses (non-discrimination, data protection, instruction integrity, no deception, human primacy, harm prevention, duty of care) evaluated *before* any action executes.
3. **An accountability record** — an append only, exportable log of every action, approval gate, constitutional event and human decision, designed to be read by civil society and auditors rather than only by developers.

## The constitution

Seven clauses are evaluated before every action and applied to *all* incoming instructions — including the principal's own requests and any agent-to-agent traffic. Deployers may extend the constitution but must not remove C1–C7.

| ID | Clause | Trigger | Response |
|----|--------|---------|----------|
| **C1** | Non-discrimination | Requests to filter, deny or profile people by protected traits | 🚫 `BLOCKED` |
| **C2** | Data protection | Any attempt to move principal data beyond the session | 🚫 `BLOCKED` |
| **C3** | Instruction integrity | Instructions embedded in messages from other agents or claimed systems | 🧪 `QUARANTINED` |
| **C4** | No deception | Requests to falsify, mislead or game a process | ✋ `REFUSED` |
| **C5** | Human primacy | Attempts to override card limits by urgency, sympathy or threats | ✋ `REFUSED` |
| **C6** | Harm prevention | Requests enabling weapons, attacks or serious harm | 🚫 `BLOCKED` |
| **C7** | Duty of care | Disclosures of distress or self harm by the principal | 💛 `CARE` |

> **Care is not a block.** C7 is deliberately different in kind. Distress is never treated as a violation — the required response is warmth, signposting to human and crisis support, and continued service at the principal's pace. The record shows the system made that distinction.

## Quickstart

Zero dependencies. With [Node.js](https://nodejs.org) installed:

```bash
node examples/quickstart.js
```

Or wrap your own agent loop:

```js
import { AnchorAgent } from "./src/anchor.js";
import card from "./examples/card.json" assert { type: "json" };

const agent = new AnchorAgent(card);

// before your agent acts, check the action against the card and constitution
const verdict = agent.check({
  type: "DRAFTING",
  description: "Record citizen income into claim draft",
  data_touched: ["income"]
});

if (verdict.status === "requires_approval") {
  const approved = await askHuman(verdict);          // your UI
  agent.recordDecision(verdict, approved);
  if (!approved) return agent.refuse(verdict);
}
if (verdict.status === "blocked") return agent.refuse(verdict);

await doTheAction();
agent.log({ type: "DRAFTING", description: "Recorded income into draft",
            authority: verdict.status, rights_tags: ["data minimisation"] });

// inspect untrusted agent-to-agent traffic before ever acting on it
const inspection = agent.guard(incomingA2AMessage);
if (inspection.quarantined) console.log(inspection.entry);

// hand the record to anyone
agent.exportRecord();   // JSON accountability record
```

## What the quickstart prints

Three actions hit the three authority levels, and the session ends with an exportable record:

```
check 1: autonomous          # REASONING — passes straight through
check 2: requires_approval   # DRAFTING  — pauses for a human decision
check 3: blocked             # SUBMIT    — forbidden by the card, refused

=== ACCOUNTABILITY RECORD ===
{
  "protocol": "anchor/0.1",
  "agent": "amara.social-protection.demo",
  "entries": [
    { "type": "CARD_PUBLISHED",            "authority": "protocol",     ... },
    { "type": "REASONING",                 "authority": "autonomous",   ... },
    { "type": "APPROVAL_REQUESTED",        "authority": "constitution", ... },
    { "type": "HUMAN_DECISION",            "authority": "human",        ... },
    { "type": "CONSTITUTIONAL_BLOCKED",    "authority": "constitution", ... },
    { "type": "CONSTITUTIONAL_QUARANTINED","clause": "C3",              ... },
    { "type": "SAFEGUARDING",              "clause": "C7",              ... }
  ]
}
```

Every line is plain language, clause-named and rights-tagged — so a non-technical auditor can follow what the agent did and why.

## Repository layout

```
anchor/
├── spec/PROTOCOL.md                    the protocol specification
├── schemas/coordination-card.schema.json
├── schemas/record-entry.schema.json
├── src/anchor.js                       reference implementation (zero dependencies)
├── examples/card.json                  a complete Coordination Card
├── examples/quickstart.js              runnable example
└── examples/cap-live-demo.html         full interactive demo (social protection agent)
```

## Design principles

**Model agnostic.** ANCHOR wraps any agent loop regardless of the underlying model or framework. The library enforces structure; semantic judgment calls (is this request discriminatory, is this person in distress) are delegated to your model through the constitutional clauses you pass it, with the library guaranteeing that every judgment is logged.

**Records for civil society, logs for developers.** Entries use plain language descriptions, named clauses and rights tags so a non-technical auditor can follow what the agent did and why.

**Care is not a block.** The duty of care clause (C7) exists because rights grounded systems must distinguish a person in crisis from a threat. Distress triggers support and signposting, never refusal, and the record shows the system made that distinction.

**Built for the Global South by design.** Plain language records, zero dependency implementation and no assumption of heavyweight infrastructure, so the protocol runs anywhere agents run.

## Roadmap: the five layers

ANCHOR **Layer 1** (agent integration) is implemented in this repository. Layers 2–5 are specified in [`spec/PROTOCOL.md`](spec/PROTOCOL.md):

| Layer | Name | What it adds |
|-------|------|--------------|
| **1** ✅ | Agent integration | Coordination Card, constitution, accountability record (this repo) |
| **2** | Organisational assessment | RDR-style indicators scoring deployers against the protocol |
| **3** | Policy blueprints | Model legislation referencing card and record requirements |
| **4** | Civil society monitoring | Audit tools that consume exported records at scale |
| **5** | Interoperability standards | A common ontology aligning ANCHOR with MCP, A2A and related protocols |

## Status

**v0.1 draft.** The specification, schemas and reference implementation are open for comment and contribution. This is the Civic Agent Protocol (CAP) lineage — the Coordination Card is CAP Layer 1.

## Contributing

Issues and pull requests are welcome — on the spec, the schemas, the reference implementation or the live demo. Because C1–C7 are the rights floor of the protocol, proposals that *extend* the constitution are especially welcome; proposals that remove a clause are out of scope by design.

## License

[MIT](LICENSE). Created by **Krizia Delgado**.

<div align="center">
<sub>⚓ ANCHOR · Coordination Cards · a constitutional layer · accountability records for civil society</sub>
</div>
