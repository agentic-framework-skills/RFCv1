# RFCv1

**RFC 2119 Normative Language** — an `alwaysApply` ruleset governing how requirements are written
across this organization: capitalized RFC 2119 key words, unique requirement IDs, verification
lines, and mechanical audit scans. It is the language layer underneath every other skill.

The ruleset is a self-contained instruction set in [`RFCv1/SKILL.md`](RFCv1/SKILL.md). It can be
loaded by any agent via the [`skills`](https://github.com/vercel-labs/skills) CLI (`npx skills`) —
or applied directly as agent instructions.

---

## Architecture diagram

```text
 requirement sentence
        │
        ▼  pick the TRUE level (absolute / default / discretionary)
 ┌──────────────────────────────────────────────────────────────┐
 │ MUST · MUST NOT · SHOULD · SHOULD NOT · MAY  (capitalized)   │
 │ + unique ID (FR-### / domain family)                         │
 │ + Verification: <test | check | artifact>                    │
 └──────────────────────────────────────────────────────────────┘
        │
        ▼  mechanical audit: lowercase scan · ID uniqueness · counts
 Clean requirements ── consumed by SPECv1 and every Domain/Synthesis skill ──┘
```

---

## What it does

`RFCv1` is an `alwaysApply` rule set with **no trigger command**. It enforces:

- **Capitalization is meaning** — `MUST`/`SHOULD`/`MAY` capitalized in requirements; lowercase never carries obligation weight.
- **One obligation, one keyword** — the level must match intent; conditions stated before the keyword.
- **IDs + verification** — every requirement is uniquely identified and followed by a `Verification:` line.
- **No contradictions** — superseded requirements are marked and recorded via `ADR-###`.
- **Auditable** — lowercase scan, ID uniqueness, and keyword counts are mechanical checks run before delivery.

**Relationship:** [SPECv1](https://github.com/agentic-framework-skills/SPECv1) builds product
specifications *using* this language (and embeds it for self-containment); RFCv1 is the discipline
itself, applied everywhere requirements are written.

---

## Requirements

- Any agent capable of loading a system prompt (or the `skills` CLI).
- No other dependencies — the definitions are embedded in the skill.

---

## Installation

### One-shot (no install)

```bash
npx skills use agentic-framework-skills/RFCv1
```

### Add to a project or agent

```bash
# Project-level
npx skills add agentic-framework-skills/RFCv1
# Global / across agents
npx skills add agentic-framework-skills/RFCv1 -g --all
```

### Or load directly

Apply [`RFCv1/SKILL.md`](RFCv1/SKILL.md) as agent instructions (`alwaysApply: true`).

---

## Usage

No command — the ruleset applies to every generation that writes requirements. To audit a document:

```bash
# lowercase keyword scan in requirement contexts (review hits in context)
grep -nE '\b(must|should|may)\b' REQUIREMENTS.md
# keyword census
for w in MUST 'MUST NOT' SHOULD 'SHOULD NOT' MAY; do printf '%s ' "$w"; grep -o "\b$w\b" REQUIREMENTS.md | wc -l; done
```

---

## Repository layout

```text
RFCv1/               # skill folder
  SKILL.md           # the ruleset (do not edit unless evolving the skill)
README.md            # this file (you are here)
LICENSE              # MIT
.gitignore           # repository ignore rules
```

### Contributing

Develop in a topic branch from the default branch: `git checkout -b feature/<topic> main` (or
`fix/<topic>`, `bugfix/<topic>`), then open a pull request into `main`. After review, merge and
tag on `main`:
`git tag -a vMAJOR.MINOR.PATCH -m "…" && git push origin vMAJOR.MINOR.PATCH`. Prefer plain
`git pull` — **no rebasing**.

---

## References

- IETF RFC 2119 — Key words for use in RFCs: <https://www.rfc-editor.org/rfc/rfc2119>
- IETF RFC 8174 — Ambiguity of uppercase vs lowercase: <https://www.rfc-editor.org/rfc/rfc8174>
- SPECv1 (specifications built on this language): <https://github.com/agentic-framework-skills/SPECv1>

---

## Author

Developed by **Jean Machuca** — [GitHub @jeanmachuca](https://github.com/jeanmachuca) ·
[Sponsor on GitHub Sponsors](https://github.com/sponsors/jeanmachuca).

---

## License

The **RFCv1 skill itself is MIT-licensed**.
