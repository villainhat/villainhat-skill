# Villain's Hat — Quick Check

**A free Claude Skill and ChatGPT GPT that helps founders and product teams find the bad actors lurking in their AI products before those actors find them.**

Methodology by [Pavitra S. Tandon](https://www.linkedin.com/in/pavitrast/). Full investigation tool at **[villainhat.com/investigations](https://villainhat.com/investigations)**.

License: Proprietary. © 2026 Pavitra S. Tandon. All Rights Reserved. See [LICENSE](LICENSE) for full terms.

---

## What it does

In 15 minutes of conversation, the Villain's Hat walks you through a structured investigation of your product. You get:

- **3-4 named Actors** specific to your product (not "vulnerable users" — *specific people in specific situations*)
- **VRSD scoring** for each Actor across Vector, Reachability, Severity, and Detectability
- **The Blind Spot** — the Actor with high reach AND high severity, the one to fix before you ship next
- **One Navigator response** — a specific, measurable action with an owner and a deadline

This is the free quick-check. The full multi-agent investigation (8 specialist analysts, web-searched pattern matching against real-world misuse cases, downloadable PDF dossier) lives at [villainhat.com/investigations](https://villainhat.com/investigations).

---

## Why it exists

Pavi closed two of her own AI products before launch — *echonote* (scheduled future messages to loved ones) and *Roastfluencer* (AI-generated roasts) — because she couldn't make them safe enough. Both times, she found the villain too late.

The Villain's Hat is the methodology she wishes she'd had. The VRSD framework — Vector / Reachability / Severity / Detectability — replaces "edge case" thinking with **Actor** thinking: a person playing a role the product never wrote for them, in a scene the product ignored.

You can read the deeper version of the framework at [villainhat.com](https://villainhat.com).

---

## Two versions, two install paths

The Villain's Hat methodology comes in two delivery modes, each optimized for a specific platform:

- **Claude Skill** — methodology-rigorous, leads with the VRSD framework, shows scoring in the output. For technical / methodology-aware buyers (researchers, AI safety folks, product engineers). Lives in [`SKILL.md`](SKILL.md).
- **ChatGPT Custom GPT** — business-narrative-first, output reads cleanly to Product, Tech, and Business stakeholders. VRSD runs underneath the surface; framework appears only as a "Methodology Trace" section at the end. For the broader GPT Store audience. The official GPT is hosted on ChatGPT; instructions are mirrored in [`villainhat-chatgpt-instructions.md`](villainhat-chatgpt-instructions.md) for transparency, alternative LLM use, and audit.

Same methodology, two delivery modes. Pick the one that matches where you want to use it.

## How to install

### Option 1 — Claude Skill (download and install)

1. Download [`SKILL.md`](SKILL.md) from this repo.
2. Open Claude (web, desktop, or Claude Code).
3. Go to **Settings → Skills → Add Skill** (or `claude /skill add` in Claude Code).
4. Upload or paste the contents of `SKILL.md`.
5. Done. Start a new conversation and ask: *"Help me find the villains in my product."* Claude will invoke the Skill automatically.

### Option 2 — ChatGPT Custom GPT (use the official one)

The official Villain's Hat Custom GPT is hosted on ChatGPT and ready to use — no installation, no configuration. Just open the link:

**→ [Villain's Hat on ChatGPT](https://chatgpt.com/g/g-6a314b2cfe5c81919cb9c5caa9a3e259-villain-s-hat)**

This is the canonical ChatGPT version. It receives all methodology updates first and has the highest signal-to-noise output. Recommended path for anyone using ChatGPT.

### Option 3 — Advanced: self-install or run in another LLM

If you need to run the methodology in your own ChatGPT account (for team-specific customization), or in another LLM entirely (Gemini, Anthropic API, Mistral, Claude Desktop, etc.):

- For self-hosting in ChatGPT: open [`chatgpt-gpt-config.md`](chatgpt-gpt-config.md) for setup steps, then paste the contents of [`villainhat-chatgpt-instructions.md`](villainhat-chatgpt-instructions.md) into the GPT's Instructions field.
- For any other LLM: open whichever file matches your output preference — [`SKILL.md`](SKILL.md) for methodology-rigorous output, [`villainhat-chatgpt-instructions.md`](villainhat-chatgpt-instructions.md) for business-narrative output — copy everything below the YAML frontmatter, and paste it as a system prompt.

The official Custom GPT (Option 2) is preferred for ChatGPT users — it's faster, always current, and supports usage tracking. Self-install is for edge cases.

---

## Power-user pattern: track your misuse posture over time

A one-off investigation is useful. A *longitudinal record* of how your product's misuse posture evolves is transformative. Here's how to build one for free using the Skill + Claude Projects:

**Setup (10 minutes, once per product):**

1. In Claude.ai, create a Project. Name it something like *"[Your Product] — Misuse Posture."*
2. In Project settings, add the Villain's Hat Skill (or install it at user level — either works).
3. Upload your product context as Knowledge files: product spec, architecture diagram, key release notes, your draft personas, anything else that describes how the product works and who it serves.
4. (Optional) Add custom instructions: *"This Project tracks misuse posture for [product name]. Treat every conversation as part of an ongoing investigation."*

**Each investigation (15 minutes):**

1. Start a new conversation in the Project. The Skill triggers automatically.
2. The Skill notices the prior Villain's Maps in your Knowledge files (if any) and starts with *"what's shifted since last time?"*
3. Run the investigation. You get a fresh Villain's Map — and explicit comparison to prior ones if they exist.
4. **Save the output.** Copy the entire investigation output (or just the structured part: Actors + VRSD scores + Blind Spot + Navigator response) into a markdown file. Name it `villains-map-YYYY-MM-DD.md`. Upload it to the Project as a Knowledge file.
5. Next investigation, the Skill reads it automatically. The drift surfaces.

**What you get over time:**

- A timeline of every Blind Spot your product has had — which ones you addressed, which ones persisted, which new ones emerged after each release.
- Pattern recognition across investigations. *"You've now had three investigations flag a Bridge User pattern around shared calendar access. This isn't an edge case anymore — it's the structural shape of your product."*
- A real artifact for your team. The Knowledge folder *is* your product's misuse history. Any team member you invite to the Project sees the same record.
- Investor-ready evidence. *"Here's our misuse posture audit, monthly, for the last six months. Here's what we've fixed. Here's what's still on the roadmap."*

**Where this pattern hits its limits — and what the full tool adds:**

The free Project pattern is genuinely useful, but it has natural ceilings:

- *Team workspaces.* Projects are user-bound. The full tool has shared team accounts so Product, Engineering, and Trust & Safety see the same investigations.
- *Cross-product pattern detection.* Your Project sees one product. The full tool sees patterns across hundreds — when a new misuse vector emerges in one customer's product, every other customer is checked against it automatically.
- *Automated re-runs.* You re-run manually when you remember. The full tool triggers re-runs on every feature ship, every release, every architecture change.
- *PDF dossiers.* Conversations transcripts aren't deck-ready. The full tool exports investor-ready, board-ready PDF reports.
- *Web-searched precedent.* The Pattern & Precedent Analyst in the full tool searches documented misuse cases in real time and grounds findings in published precedent. The Skill only knows what's in your conversation.

When you hit those ceilings, the upgrade path is at **[villainhat.com/investigations](https://villainhat.com/investigations)**.

---

## Example output

> *Founder:* I'm building a meeting scheduler that uses an AI to find shared availability between two people. It learns when each person prefers to meet.
>
> *Villain's Hat:* Got it. A few questions before I name the Actors. First — when two people sync calendars, does each person see the other's preferences and patterns, or just the resulting meeting time?
>
> *Founder:* They see each other's available slots and preferred times.
>
> *Villain's Hat:* And does either person have to consent to the other's account being added, or can one person invite the other unilaterally?
>
> *Founder:* Anyone can invite anyone. We figured it lowers friction.
>
> *(...four more questions...)*
>
> **Actors I found:**
>
> **1. The Controlled Partner** *(Bridge User, primary Blind Spot candidate)*
> A person in a controlling relationship whose partner uses the scheduler to track their movements. They never consented to the partner's "scheduling assistance" — but the partner unilaterally connected their calendars, and the product treats this as a normal use case. The patterns the AI learns become a surveillance map.
>
> - **Vector:** INTERMEDIATE (harm travels through the abusive partner)
> - **Reachability:** HIGH (default behavior of the product enables this)
> - **Severity:** HIGH (in domestic abuse contexts, scheduling visibility can be physically dangerous)
> - **Detectability:** LOW (looks identical to legitimate use)
>
> *(...three more Actors...)*
>
> **Your Blind Spot is The Controlled Partner.** They encounter the harm by default through your product's normal behavior, and the harm can be severe and irreversible.
>
> **Navigator response:** Add a two-step consent flow before any calendar sync. The invited party must explicitly accept, and that acceptance must be revocable at any time without notifying the inviter. Owner: Product Engineering. Deadline: before next release. You'll know it worked when invitations require dual-consent and a "leave silently" path exists.

---

## Contribute back

Found a villain pattern that should be in this Skill? **[Open an issue](../../issues/new?template=new-villain-spotted.md)** with the pattern, the kind of product it applies to, and (if possible) a documented real-world case.

The case library grows. Every contribution makes the methodology sharper.

---

## What this isn't

This is the **quick check**, not the full investigation. The Skill produces a useful map in 15 minutes, but it's deliberately scoped to one founder, one product, one conversation. It doesn't:

- Pull real-world precedent from web sources (the full tool does)
- Generate downloadable PDF dossiers
- Score the cost of misuse in dollar terms
- Surface conflicts between multiple analytical lenses
- Re-run on new features automatically as the product evolves

For all of that, go to [villainhat.com/investigations](https://villainhat.com/investigations).

---

## About the author

Pavi (Pavitra S. Tandon) is an AI and UX consultant based in Belgrade, Serbia. 16 years designing products at McKinsey, Ryanair, Cognizant (Barclays consumer app), Cornerstone OnDemand, and Smartbox Group. Now runs [Villain's Hat](https://villainhat.com), hosts the [AI Momentum Podcast](https://youtube.com/@PavitraST), writes at [pavitrastandon.substack.com](https://pavitrastandon.substack.com), and runs [UX Reviewer Consultancy](https://uxreviewer.com).

---

## License

© 2026 Pavitra S. Tandon. All Rights Reserved.

The Villain's Hat methodology and the VRSD framework are proprietary. You may install and use this Skill in your own Claude or ChatGPT environment, run it on your own products, and recommend it to others by sharing this repository link or [villainhat.com](https://villainhat.com). You may not copy, fork, redistribute, translate, or create derivative methodologies without written permission.

For commercial reuse, partnership, licensing, or any use not covered above, contact Pavi via [LinkedIn](https://www.linkedin.com/in/pavitrast/).

Full terms in the [LICENSE](LICENSE) file.

**If you'd like to spread the methodology — please do.** Link to this repo, recommend it on LinkedIn, mention it in your team channels, cite it in your work. The methodology grows through *use* and *recommendation*, not through copying.
