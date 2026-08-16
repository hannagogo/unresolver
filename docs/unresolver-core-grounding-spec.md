---
pdm_version: "0.1"
id: unresolver-core-grounding
name: Unresolver Core Grounding
slug: unresolver-core-grounding
type: specification.core
status: draft
created_at: 2026-08-17
updated_at: 2026-08-17
owners:
  - hannagogo
scope: unresolver-core
relations: []
---

# Unresolver Core Grounding

## Purpose

Unresolver exists to explore whether **connection and grounding can be systematized without prematurely resolving meaning**.

Its core concern is not generating surprising ideas, clever copy, or a single plausible interpretation. Those may emerge as consequences. The core responsibility is to preserve and examine the conditions under which two or more domains, observations, problems, histories, functions, or values can be meaningfully connected and grounded.

A useful connection must not be accepted merely because it sounds coherent. Unresolver should help keep candidate connections open long enough to examine what they are grounded in, where they fail, and whether a stronger connection exists.

## Scope

This specification defines the current semantic boundary of Unresolver Core.

It applies to reasoning workflows in which a surface problem or intervention must be connected to deeper context, including but not limited to:

- design and branding
- business and product proposals
- research and study
- cultural or historical interpretation
- concept development
- copy and narrative development
- system and service design

This specification does not yet define a concrete UI, storage model, LLM orchestration strategy, or scoring algorithm.

## Requirements

### 1. Preserve the surface anchor

Unresolver MUST retain the original practical anchor: the observed problem, intended intervention, known constraints, and ordinary functional merits.

A deep study that cannot reconnect to the practical anchor is incomplete for applied use.

### 2. Permit deliberate departure from the surface solution

Unresolver MUST allow reasoning to leave the immediate solution space temporarily.

For example, a Web renewal problem may require study of the history, social role, participants, media, continuity, discontinuity, or cultural meaning of the underlying activity rather than continued optimization of Web features.

### 3. Expose candidate connections without forcing convergence

Unresolver SHOULD surface multiple possible connection points between the practical anchor and deeper context.

Examples include:

- information accumulation ↔ cultural continuity
- reduced communication labor ↔ concentration on core practice
- customer contact ↔ the role of an audience in sustaining a performing art
- digital mediation ↔ historical changes in how a culture encounters its public

These are candidate connections, not conclusions.

### 4. Require grounding for connection

A candidate connection MUST remain distinguishable from a grounded connection.

Grounding may include:

- historical evidence
- observed operational reality
- domain structure
- stakeholder relationships
- causal or functional linkage
- explicit human value judgment

Similarity of wording or metaphor alone is insufficient grounding.

### 5. Preserve unresolved states

Unresolver MUST be able to retain:

- ambiguity
- contradiction
- missing evidence
- competing interpretations
- partial connections
- unexplained discontinuities

The system MUST NOT silently convert these states into a clean narrative merely because a plausible narrative can be generated.

### 6. Treat surprise as an emergent property, not an objective

Unresolver MUST NOT optimize directly for novelty or surprise.

Unexpected perspectives may emerge when a well-grounded connection differs from conventional categorization, common explanation, or the initial framing. Such surprise is a consequence of better connection discovery, not the success criterion itself.

### 7. Keep human value judgment explicit

Where the importance, usefulness, elegance, cultural meaning, or strategic value of a connection depends on judgment, Unresolver SHOULD expose that judgment boundary rather than simulate certainty.

The system may support exploration and comparison; it must not hide normative selection inside apparent factual inference.

### 8. Return to the practical merit

After a deeper connection is identified, Unresolver SHOULD reconnect the resulting value to the original functional merits and intervention.

The purpose is not to replace practical benefits with abstract meaning, but to explain why those benefits matter in the deeper structure of the domain.

A useful applied reasoning path therefore resembles:

`Surface Anchor → Functional Merit → Deep Study → Candidate Connections → Grounding / Unresolved State → Value Judgment → Reframing → Reconnection to Merit`

This is a reasoning shape, not yet a mandatory processing pipeline.

## Current interpretation

A central failure mode of generative AI is premature semantic convergence: once given several facts, it tends to produce the most coherent available explanation and then continue reasoning inside that explanation.

Unresolver should instead make the **connection surface** inspectable before convergence. It should help distinguish:

- what is known
- what appears connected
- why it appears connected
- what remains unresolved
- what would strengthen or break the connection
- which part is evidence and which part is value judgment

The objective is not to avoid resolution forever. It is to improve the quality of eventual resolution by preventing unsupported connection from becoming invisible.

## Example: cultural practice and Web renewal

A surface problem may begin as "the Web site is old" and the immediate functional merits may be "easier publishing, easier ticket sales, less manual administration, and reusable information."

A deeper study may reveal that the practice has historically survived through changing relationships between practitioners, media, and audiences. This can create a candidate connection between information infrastructure and continuity of the practice.

Unresolver should not immediately conclude that "digital transformation preserves tradition." Instead it should retain questions such as:

- Is the historical claim actually supported?
- Is the audience constitutive of the practice or merely a customer?
- Does digital recording support continuity, or does it change what is being transmitted?
- Which operational benefits genuinely contribute to continuity?
- Where is the connection causal, and where is it only metaphorical?

Only after those questions are examined should the reasoning be converted into value, narrative, or proposal language.

## Open questions

The following remain intentionally unresolved:

- What is the minimum representation of a connection candidate?
- How should grounding evidence be represented?
- How should competing or contradictory connections coexist?
- Which operations belong in Unresolver Core versus domain-specific Study profiles?
- How should human selection and value judgment be recorded?
- How should Unresolver interact with external research, BMI, design-creative systems, and proposal generation without becoming their orchestration layer?
