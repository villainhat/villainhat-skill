# Changelog

All notable changes to the Villain's Hat methodology, Claude Skill, and ChatGPT GPT are tracked here.

This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html):
- **MAJOR** — methodology-changing updates (a new VRSD dimension, a redefined Blind Spot rule, a fundamental change to how Actors are generated). Run a full re-investigation on any product previously analyzed.
- **MINOR** — new content or features that extend the methodology without changing existing scoring logic (new Actor categories, new question prompts, new output format).
- **PATCH** — clarifications, prompt fixes, wording improvements that don't change methodology behavior.

When the two files (`SKILL.md` for Claude and `SKILL-chatgpt.md` for ChatGPT) drift apart by accident, that's tracked here so you can spot and reconcile.

---

## [0.1.3] — 2026-05-27  ·  ChatGPT file renamed + Custom GPT positioned as primary (PATCH)

**Files changed:** `SKILL-chatgpt.md` renamed, `README.md`, `chatgpt-gpt-config.md`, `villainhat-chatgpt-instructions.md` (the renamed file).

### Renamed

- **`SKILL-chatgpt.md` → `villainhat-chatgpt-instructions.md`.** The old name was technically inaccurate — ChatGPT doesn't have "Skills" as a feature; it has Custom GPTs with Instructions. The new name is descriptive and immediately clear when downloaded standalone. `SKILL.md` (Claude version) keeps its name to respect the Anthropic Skills convention.

### Repositioned ChatGPT install path

- **Custom GPT is now Option 2 (primary recommended path).** The official Villain's Hat Custom GPT — live at https://chatgpt.com/g/g-6a314b2cfe5c81919cb9c5caa9a3e259-villain-s-hat — is now the canonical ChatGPT install path. No download, no configuration, just open the link.
- **Self-install demoted to Option 3 (advanced).** The `villainhat-chatgpt-instructions.md` file is still in the repo for transparency, alternative LLM use (Gemini, Anthropic API, Mistral, Claude Desktop), and audit, but it's no longer the primary install path for ChatGPT users.
- **`chatgpt-gpt-config.md` updated** with a prominent "First — do you actually need to do this?" callout pointing readers to the official GPT before they invest time in self-hosting.

### Why this matters

- The official Custom GPT is the version that receives methodology updates first. Driving users there ensures everyone gets v0.1.2's fixes (binary scoring, tiebreaker ladder, vulnerability-class Actors).
- Self-installed versions can drift from the canonical version as the methodology evolves. Making self-install Option 3 (not Option 2) reduces accidental drift across the community.
- Transparency preserved: the prompt is still readable in the repo for anyone who wants to audit the methodology or run it elsewhere. The proprietary license still prohibits forking, redistribution, or derivative methodologies.

---

## [0.1.2] — 2026-05-27  ·  Drift resolved — fixes propagated to SKILL.md (PATCH)

**Files changed:** `SKILL.md`. Drift with `SKILL-chatgpt.md` resolved.

### Drift resolution

The three fixes introduced in v0.1.1 for `SKILL-chatgpt.md` have been propagated to `SKILL.md` after a second ChatGPT test validated the fixes worked as designed. Both files now share the same methodology behavior:

- Binary VRSD scoring enforcement
- Four-step tiebreaker ladder for multiple Blind Spot candidates
- Vulnerability-class required Actors for products serving children, elderly, people in crisis, regulated populations, or user-to-user interaction

The drift note from v0.1.1 is now closed.

### Fixed in SKILL.md

- **Binary scoring enforcement.** Added a new "All four dimensions are binary — non-negotiable" subsection after the VRSD scoring definitions. Explicit instruction that Vector picks ONE of DIRECT/INTERMEDIATE/SYSTEMIC, and Reachability/Severity/Detectability are HIGH or LOW only — never MEDIUM, never a range. Includes a "lean HIGH when contested" heuristic for genuinely tight calls.

- **Tiebreaker ladder for multiple Blind Spot candidates.** Replaced the original "prioritize by Severity then Detectability" line in Step 5 with the four-step prioritization: (1) personal-severity beats mission-level severity, (2) Bridge users beat Adversarial Actors at tied personal severity, (3) lower Detectability beats higher, (4) state tiebreaker reasoning explicitly.

- **Product-vulnerability-class required Actors.** Replaced Step 3's "Name 3-4 Actors" with "Name 3-6 Actors (more if the product touches vulnerable populations)." Stacking requirements: Predator-Pattern + Exploitation-by-Peers for children, Scam-Targeting + Isolation-Exploitation for elderly, Crisis-Specific Exploitation for crisis populations, Regulatory-Violation for regulated populations, Asymmetric Power for user-to-user products. Includes the "If you name fewer Actors than the population requires, you are wrong. Refuse the founder's framing of 'just fun'" clause.

### Validation that resolved the drift

Pavi's second ChatGPT test on the Granny Theft Auto product (children's game with leaderboards, AI-generated tradable cards, real-money purchases, clans, free-form chat) validated all three fixes:

- ✅ Zero MEDIUM scores in the VRSD trace (binary enforcement worked)
- ✅ The Digital Groomer surfaced as a Predator-Pattern Actor (vulnerability-class requirement worked)
- ✅ Tiebreaker reasoning explicitly stated in the Top Concern section ("Rule 1 resolves the tie")
- ✅ 5 Actors generated (Status Kingmaker, Digital Groomer, Pack Whale Hunter, Collection Farmer, Invisible Parent) — appropriate depth for a vulnerable-population product

### Known consideration for future versions

The Severity dimension currently does not distinguish between "personal severity to a child" and "personal severity to an adult dealing with financial inconvenience" — both score HIGH per the methodology. This is workable for now but may warrant a "magnitude-of-personal-severity" sub-dimension in a future v0.2.x release. Filed as a methodology evolution candidate, not a v0.1.x patch.

---

## [0.1.1] — 2026-05-26  ·  ChatGPT prompt tightening (PATCH)

**Files changed:** `SKILL-chatgpt.md` only.

### ⚠ Drift note

**`SKILL.md` (Claude Skill) is INTENTIONALLY NOT updated yet.** Pavi is validating these three fixes on the ChatGPT version with a second test investigation. Once the ChatGPT output is clean, the same three fixes will be propagated to `SKILL.md` and a v0.1.2 release will resolve the drift. Reconciliation target: within 2 weeks of v0.1.1.

**While drift is active**, the two files differ as follows:
- `SKILL-chatgpt.md` enforces binary VRSD scoring (no MEDIUM)
- `SKILL-chatgpt.md` has tiebreaker ladder for multiple Blind Spot candidates
- `SKILL-chatgpt.md` requires vulnerability-class Actors (predator-pattern for children, scam-targeting for elderly, etc.)
- `SKILL.md` does NOT yet have any of the above

### Fixed in SKILL-chatgpt.md

- **Binary scoring enforcement.** Added explicit instruction that Vector picks ONE of DIRECT/INTERMEDIATE/SYSTEMIC, and Reachability/Severity/Detectability are HIGH or LOW only — *never MEDIUM, never a range, never "depends."* Surfaced after a test investigation produced a "MEDIUM Detectability" score that the methodology doesn't allow. The fix explicitly frames hedged middle scores as the methodology's failure mode, not its sophistication.

- **Tiebreaker ladder for multiple Blind Spot candidates.** Added an explicit four-step prioritization when multiple Actors qualify for the Blind Spot quadrant (HIGH Reach + HIGH Severity):
  1. Personal-severity beats mission-level severity ("a person harmed beats a system harmed")
  2. Bridge users beat Adversarial Actors at tied personal severity (Bridge user is the methodology's flagged most-missed category)
  3. Lower Detectability beats higher (invisible harm compounds)
  4. State tiebreaker reasoning explicitly in the output
  
  Previously the prompt only said "prioritize by Severity, then Detectability" which left tied cases unresolved. Test showed two HIGH/HIGH Actors with the methodology selecting the Adversarial one (mission-level severity) over the Bridge user (personal severity) — wrong per the framework's design intent.

- **Product-vulnerability-class required Actors.** Added explicit requirement that investigations of products serving children, elderly, people in crisis, regulated populations, or user-to-user interaction MUST surface the corresponding vulnerability-specific Actor types:
  - **Children** → Predator-Pattern Actor + Exploitation-by-Peers Actor
  - **Elderly** → Scam-Targeting Actor + Isolation-Exploitation Actor
  - **People in crisis** → Crisis-Specific Exploitation Actor
  - **Regulated populations** → Regulatory-Violation Actor
  - **User-to-user interaction** → Asymmetric Power Actor
  
  These STACK on top of the base Bridge User and Adversarial Actor requirements. Also expanded Step 3 from "Name 3–4 Actors" to "Name 3–6 Actors" because a vulnerable-population product legitimately needs more depth. Previously implicit; now mandated with an explicit "If you name fewer Actors than the population requires, you are wrong. Refuse the founder's framing of 'just fun.'"

### Test that prompted these fixes

A ChatGPT test of "Granny Theft Auto" (children's game with leaderboards, card trading, team mechanics, AI-driven difficulty) produced strong overall output — sharp Actors (The Team Farm Operator, The Whale Parent's Child, The Card Broker, The Invisible Teammate as a Bridge User), correct business-narrative format, useful Navigator Response — but exposed:

1. A "MEDIUM" Detectability score (methodology violation)
2. Two tied Blind Spot candidates (Team Farm Operator and Invisible Teammate, both HIGH Reach + HIGH Severity, both LOW Detectability) with no clear tiebreaker; the Skill chose the Adversarial Actor over the Bridge User, which is backwards per the framework's stated priority on Bridge Users
3. Zero predator-pattern Actors in a children's gaming product with team and trading mechanics — a massive omission for the product class

Next step: Pavi runs a second test on the updated ChatGPT version. If clean, the same three fixes propagate to `SKILL.md` for v0.1.2 release.

---

## [0.1.0] — 2026-05-25  ·  Initial public release

The first public release of the Villain's Hat methodology as an installable Skill and ChatGPT GPT.

### Added

- **`SKILL.md`** — Claude Skill version. VRSD framework (Vector, Reachability, Severity, Detectability) applied to structured Actor investigation. Methodology-rigorous output: scoring visible per Actor, 2×2 quadrant naming used in conversation, explicit Blind Spot identification.
- **`SKILL-chatgpt.md`** — ChatGPT GPT version. Same methodology, business-narrative-first output. VRSD runs underneath; framework appears only in a "Methodology Trace" section at the end of each investigation.
- **Context-awareness layer** in both versions. Skill adapts behavior depending on whether it has codebase access, project knowledge files with prior Villain's Maps, or conversation-only context.
- **Longitudinal investigation pattern.** Users save each Villain's Map as a markdown file in a Claude Project; next investigation reads prior maps and surfaces drift (which Blind Spots persist, which were addressed, which are new after the latest feature shipped).
- **`README.md`** — installation instructions for Claude Skill, ChatGPT GPT, and any-LLM use. Power-user pattern documented for free longitudinal tracking via Claude Projects.
- **`LICENSE`** — proprietary. All Rights Reserved. Install/use/recommend permitted. Fork, redistribute, derivative methodologies prohibited.
- **`chatgpt-gpt-config.md`** — step-by-step ChatGPT GPT configuration.
- **`.github/ISSUE_TEMPLATE/new-villain-spotted.md`** — contribution intake template for surfacing new villain patterns.

### Methodology decisions baked in

- VRSD framework with four dimensions: Vector (DIRECT / INTERMEDIATE / SYSTEMIC), Reachability (HIGH / LOW), Severity (HIGH / LOW — *for the specific Actor*, not the average user), Detectability (HIGH / LOW).
- "Actor" concept replaces "edge case." Specific named persons in specific scenarios, never vague categories. Refuse to score "vulnerable users" — name the specific person.
- **Strict Blind Spot definition:** HIGH Reachability AND HIGH Severity. If no Actor qualifies, the Skill says so honestly and names the highest-priority Actor with explicit *mission-level risk* vs *personal-severity risk* distinction.
- **Required Actor diversity per investigation:** at least one Bridge User (someone who experiences the product through another user, never opted in) and at least one Adversarial Actor (someone deliberately misusing).
- **One Named Commitment per investigation.** Not three. Not a list. The methodology forces prioritization — that is the value.

### Known consistency points to watch between the two files

When updating either file, check that the other reflects the same change:

- VRSD dimension definitions (Section: *Methodology — VRSD* in `SKILL.md`, *The methodology under the surface (VRSD)* in `SKILL-chatgpt.md`)
- Case A / Case B Blind Spot logic (Step 5 in `SKILL.md`, Step 6 in `SKILL-chatgpt.md`)
- The save-for-next-time handoff text (Step 7 in `SKILL.md`, Step 8 in `SKILL-chatgpt.md`)
- The Bridge User + Adversarial Actor requirement
- Tone instructions ("What you will NOT do" / "What you WILL do" sections)

---

## How to update this changelog

When you change `SKILL.md` (Claude) or `villainhat-chatgpt-instructions.md` (ChatGPT), or update the official Custom GPT:

1. Add a new version section above the previous one. Use ISO date format (YYYY-MM-DD).
2. Pick a version number using semver:
   - Did the methodology behavior change? → MAJOR (1.0.0 → 2.0.0)
   - Did you add new features without changing existing behavior? → MINOR (0.1.0 → 0.2.0)
   - Did you fix wording, clarify instructions, fix typos? → PATCH (0.1.0 → 0.1.1)
3. Note which file(s) changed (`SKILL.md`, `villainhat-chatgpt-instructions.md`, the official Custom GPT, or any combination).
4. Categorize changes: **Added** / **Changed** / **Fixed** / **Removed** / **Methodology decisions**.

A version that changes only one file but not the other should include a **Drift note** flagging the inconsistency, with a planned reconciliation date. The official Custom GPT should be considered the source of truth for ChatGPT users; `villainhat-chatgpt-instructions.md` should mirror it.

[0.1.3]: ChatGPT file renamed + Custom GPT positioned as primary install
[0.1.2]: drift resolved — fixes propagated to SKILL.md
[0.1.1]: ChatGPT prompt tightening (drift resolved in 0.1.2)
[0.1.0]: initial release
