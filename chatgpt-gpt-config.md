# ChatGPT Custom GPT Configuration

> **First — do you actually need to do this?**
>
> The official Villain's Hat Custom GPT is already live and free to use:
> **→ [Villain's Hat on ChatGPT](https://chatgpt.com/g/g-6a314b2cfe5c81919cb9c5caa9a3e259-villain-s-hat)**
>
> The official GPT gets all methodology updates first. For most users, that's the right path.
>
> **Use this configuration file ONLY if you need to:**
> - Self-host a private version of the GPT for your team (with custom instructions on top)
> - Run the methodology in another LLM (Gemini, Anthropic API, Mistral, Claude Desktop, etc.)
> - Audit or fork the methodology under the proprietary license terms
>
> Otherwise, just use the [official GPT](https://chatgpt.com/g/g-6a314b2cfe5c81919cb9c5caa9a3e259-villain-s-hat). That's the recommended path.

---

Copy each field below into the ChatGPT "Configure" tab when creating the GPT.

---

## Name

```
Villain's Hat — Find the Bad Actors in Your AI Product
```

(Or shorter: `Villain's Hat`)

---

## Description

```
Find the human bad actors lurking in your AI product before they find you. 15-minute structured investigation using the VRSD framework. Methodology by Pavitra S. Tandon. Full tool at villainhat.com/investigations.
```

---

## Instructions

**Use `villainhat-chatgpt-instructions.md` — NOT the main `SKILL.md` file.**

The two files are different versions of the same methodology, optimized for different platforms:

- `SKILL.md` = Claude Skill version. Methodology-rigorous, leads with VRSD framework, shows scoring tables in output. Optimized for technical/methodology-aware buyers.
- `villainhat-chatgpt-instructions.md` = ChatGPT GPT version. Business-narrative-first, output reads cleanly to Product, Tech, and Business stakeholders. VRSD runs underneath; framework appears only as a "Methodology Trace" section at the end. Optimized for the higher-volume, more diverse GPT Store audience.

Paste the entire contents of `villainhat-chatgpt-instructions.md` (everything BELOW the YAML frontmatter — start from `# Villain's Hat — Business Narrative Edition (for ChatGPT)`) into the ChatGPT Instructions field.

If the field has a character limit and the full prompt is too long, prioritize keeping these sections intact:
- Core principle
- The methodology under the surface (VRSD)
- Actors, not edge cases
- How to run the conversation (Steps 1–8, all of them — especially Step 5 output format and Step 6 Top Concern logic)
- Tone
- What you will NOT do
- What you WILL do

You can shorten the Actor examples in the methodology section if needed.

---

## Conversation starters

```
Help me find the villains in my AI product before I ship.
```

```
I'm building [product type]. Who could misuse it?
```

```
Walk me through a Villain's Hat investigation on my product.
```

```
What's the most-missed type of bad actor in AI products?
```

---

## Capabilities to enable

- ✅ **Web Browsing** — useful for the GPT to look up patterns when relevant
- ❌ DALL·E Image Generation — not needed
- ❌ Code Interpreter — not needed for the quick check

---

## Knowledge files

Optional — you can upload the following from this repo as knowledge files for extra grounding:

- `SKILL.md` (the methodology in full)
- `README.md` (the project context)

These give the GPT more context to draw from but aren't strictly required if the instructions are the SKILL.md content.

---

## Profile picture

Use the Villain's Hat logo from villainhat.com — solid black square with white "VILLAIN" chip, similar to the brand identity on the site. If you don't have an image ready, ChatGPT will generate one — describe it as: *"A simple, bold logo. Black background. Three white letters arranged as a stylized hat silhouette. Minimalist. Slightly menacing but professional."*

---

## Visibility settings

For the launch, choose:

- **"Anyone with a link"** — easiest to share via LinkedIn, Substack, podcast description, email. Doesn't require GPT Store approval.

Later, once you have feedback and have iterated 1-2 times:

- **"Public"** — submit to the GPT Store for discovery. Requires ChatGPT Plus or Teams to publish publicly. Listings are searchable and the GPT can rank for searches like "AI safety", "product audit", "misuse check".

---

## Suggested category for GPT Store

- Primary: **Research & Analysis** — this is what the GPT actually does (investigate, analyze, score, produce structured findings). Users browsing this category are looking for analytical tools, so signal-to-noise is much higher than Productivity (lower volume but ~5–10x more qualified for your target buyer: product managers, founders, AI builders, safety researchers).
- Tags: AI safety, product management, misuse audit, founders, AI ethics, risk analysis, product investigation

---

## After publishing

1. Copy the share link.
2. Post on LinkedIn announcing it (see suggested LinkedIn copy in `README.md` or in your 30-day content calendar).
3. Add the link to your villainhat.com homepage as "Try the free Quick Check on ChatGPT or Claude."
4. Mention it on the AI Momentum Podcast.
5. Submit to GPT Store for discovery (optional but recommended once it's stable).
