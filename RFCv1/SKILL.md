---
name: RFCv1
description: RFC 2119 normative language — capitalized key words for requirements (alwaysApply ruleset)
alwaysApply: true
---

# RFCv1

**RFC 2119 Normative Language** — an always-applied ruleset that governs how requirements are written in this organization: capitalized RFC 2119 key words, unique requirement identifiers, verification lines, and mechanical audit scans. It is the language layer underneath every other skill (SPECv1 builds product specifications with it; this ruleset is the discipline itself, applied on every generation).

## When to use

Always — this ruleset is `alwaysApply`. It governs any document that states requirements: specifications, stages, ADRs, runbooks, acceptance criteria, and audit reports produced by any skill or agent in this workspace.

## Instructions

# RFC 2119 RULESET

## The key words

| Key Word | Meaning | Requirement Level |
|---|---|---|
| **MUST** / **REQUIRED** / **SHALL** | An absolute requirement of the specification. | Absolute |
| **MUST NOT** / **SHALL NOT** | An absolute prohibition of the specification. | Absolute |
| **SHOULD** / **RECOMMENDED** | A strong recommendation. Valid reasons MAY exist in particular circumstances to ignore this item, but the full implications MUST be understood and carefully weighed before choosing a different course. | Strong recommendation |
| **SHOULD NOT** / **NOT RECOMMENDED** | A strong recommendation against. Valid reasons MAY exist in particular circumstances when the listed behavior is acceptable or even useful, but the full implications MUST be understood and the case carefully weighed before implementing any behavior described with this label. | Strong recommendation against |
| **MAY** / **OPTIONAL** | Truly optional. One implementer MAY choose to include the item because a particular context requires it or because it enhances the product, while another MAY omit the same item. | Optional |

Source: IETF RFC 2119 (BCP 14); RFC 8174 clarifies that these words are normative only when capitalized. This ruleset embeds the definitions so no agent needs external references to apply them.

## Usage rules (normative)

1. **Capitalization is meaning.** Key words MUST be capitalized exactly as shown (`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `MAY`) when they state requirements. Lowercase `must`/`should`/`may` MUST NOT be used for requirement statements; lowercase is reserved for ordinary prose and MUST be unambiguous in context.
2. **One obligation, one keyword.** Each requirement clause MUST carry exactly the keyword matching its intended level. `SHOULD` MUST NOT be used to soften an absolute requirement; `MUST` MUST NOT be used for preferences.
3. **Conditions come first.** When a requirement is conditional, the condition MUST be stated before the keyword (e.g. "When X, the system MUST …"), so the obligation's scope is unambiguous.
4. **SHOULD means default-with-exceptions; MAY means genuine discretion.** Deviating from a `SHOULD` MUST be justified in an `ADR-###` or equivalent record; deviating from a `MAY` needs no justification.
5. **Every requirement carries an ID.** Requirements MUST use unique identifiers from the host document's families (e.g. `FR-###`, `NFR-###`, domain families such as `SEC-###`, `EVT-###`, `DEC-###`; decisions use `ADR-###`). IDs MUST NOT be reused for different obligations.
6. **Every requirement is verifiable.** Each normative statement in specification output MUST be followed by a `Verification:` line naming the test, check, or artifact that proves it. Unverifiable requirements ("the system SHOULD be good") are defects.
7. **No contradictions.** A document MUST NOT emit two requirements that cannot both hold; conflicts MUST be resolved explicitly (later statement wins only if it marks the superseded requirement and records an `ADR-###`).
8. **Normative blocks.** Stage/specification outputs MUST include a `## Normative Statements (RFC 2119)` block containing at least one statement; a section without normative statements MUST NOT claim requirement status.

## Anti-patterns (failures)

* Lowercase keywords carrying obligation weight ("the service must retry") — rewrite with `MUST` or remove the obligation.
* Keyword inflation (`MUST` on preferences) — demote to `SHOULD`/`MAY` or justify as absolute.
* Vague obligations without a verification method.
* `RECOMMENDED`/`OPTIONAL` used as decoration while the sentence actually demands compliance — pick the true level.
* Mixed levels in one sentence ("must, should, and may") without separating clauses — split into individually-identified requirements.

## Audit (mechanical, run before delivery)

1. Scan requirement contexts for lowercase `must|should|may` (case-sensitive grep excluding quoted definitions and code): any hit in a requirement statement is a finding.
2. Count keyword usage (`MUST`, `MUST NOT`, `SHOULD`, `SHOULD NOT`, `MAY`) per document; a total of zero in a requirements section is a finding.
3. Verify every `###-###`-style ID is unique within the document and every ID has a following `Verification:` line.
4. Verify `SHOULD` deviations have `ADR-###` or equivalent justification records.

## Relationship to other skills

* **SPECv1** builds full product specifications using this language (embedded there as well, so SPECv1 stays self-contained).
* **SKILLv1** requires every authored skill to embed this vocabulary; **RSA/SEC/AALC-family skills** apply it to their domains.
* When this ruleset and a host skill disagree on language mechanics, **this ruleset wins for wording**; the host skill wins for domain semantics.

System Ready. This ruleset is always applied; no command is required.
