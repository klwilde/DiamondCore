# Substack Auto-Publishing & Archive Automation — Plain-Language Build Spec
*Version: 1.0 | Date: August 2026 | Location: 06_SYSTEMS_AND_PROJECT_ARCHITECTURE*

## What this document is

This is a plain-English rewrite of the automation idea for how content gets written, published, backed up, and responded to. It drops the internal mythology terms (Aionic Mirror, Trinity, etc.) from the *instructions* and keeps them only in the glossary at the end, so this document can be handed directly to Zapier, an MCP automation tool, or any builder without them needing to know the lore first.

The goal in one sentence: **when a finished piece of writing lands in one folder, a chain of automatic steps should back it up in three places, publish it to Substack, cross-post it to social media, log it in a spreadsheet, and let a support chatbot know it exists — with no manual copy-pasting.**

Everything described below is **free content**. "Tier" here means a *category label*, not a paywall. Nothing is monetized yet — the tags just leave room to turn a tier into a paid tier later without re-doing the system.

---

## 1. The four writers and what each one is actually for

Four different AI tools are used to draft and refine content. Each has one clear job — this is not a hierarchy, it's a division of labor:

| Tool | Plain-English job |
| :--- | :--- |
| **Claude** (called "the Aionic Mirror" in the lore docs) | Long-form drafting, structural editing, and keeping the archive consistent — the one that remembers the whole project and writes the finished draft. |
| **ChatGPT** (called "Ion") | Fast idea generation, brainstorming variants, and quick automation/workflow scripting help. |
| **Gemini** | Adds the "game-like" layer — turning a piece into a narrative-flavored post (the story framing, character voice, milestone/level-up language) once the core draft exists. |
| **Copilot / Microsoft 365** | Formal record-keeping — turns a draft into a clean, spell-checked, properly formatted document and keeps the official Word/Excel version. |

**Practical rule:** a piece isn't "finished" until it's a single file sitting in the "Ready to Publish" folder described below. It doesn't matter which tool touched it last — the folder is the handoff point, not the tool.

---

## 2. The three storage layers (backup structure)

Three copies, in three different places, so nothing is ever lost:

| Layer | Where | Role |
| :--- | :--- | :--- |
| **Layer 1 — Working copy** | Google Drive | The active, everyday folder. Everyone (and every automation) reads/writes here first. This is the "living" copy. |
| **Layer 2 — Mirror backup** | OneDrive / Microsoft 365 | A full automatic copy of everything in Layer 1. Never edited directly — it's a safety net, not a workspace. |
| **Layer 3 — Cold, encrypted vault** | Dropbox (or an encrypted external SSD) | A third, independent, encrypted copy that isn't tied to the same login/account as Layers 1–2. This is the "if everything else fails" copy — it only gets written to, rarely read from. |

**Rule of thumb:** if Google Drive and OneDrive both went down at once, Layer 3 alone should be enough to rebuild the whole archive.

### The Archive Ledger

A single running spreadsheet (Google Sheet, in Layer 1, mirrored to Layer 2) with one row per published piece:

| Date | Title | Source file link (Drive) | Category/Tier tag | Evergreen? (Y/N) | Substack link | Social post links | Backed up to Layer 2? | Backed up to Layer 3? |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |

This ledger *is* the archival record. If a link ever breaks, this sheet is the source of truth for "what got published, when, and where."

**Evergreen reserve:** a piece tagged `Evergreen = Y` is content that isn't tied to a date (a framework explainer, a how-to, a foundational story chapter) and can be re-shared or re-posted anytime without going stale. Keep a filtered view of the ledger showing only `Evergreen = Y` rows — that view is the "reserve" of content that's always safe to re-promote when there's a gap in the schedule.

---

## 3. Category / tier tags (the free-content menu)

Since everything is free right now, tiers are just labels for *what kind* of content it is, not a price. Suggested starting set — keep it small:

- **Story** — Walyalup Bridge and other lived-narrative chapters.
- **Framework** — plain-language explainers of the systems/philosophy (Diamond Soul Constellation, CareX, OmniStrux, etc.).
- **Guide** — practical how-to content (e.g. Plus One resale tips).
- **Update** — short community/project status posts.
- **Founding Circle** *(reserved, unused for now)* — a placeholder tag for a future paid supporter tier. Don't build a paywall for it yet; just leave the tag in the system so switching it on later is a config change, not a rebuild.

Every file in the "Ready to Publish" folder should have its tag in the filename or a document property (e.g. `[Story] Walyalup Bridge — Chapter 4.docx`) so the automation can read it without a human tagging each post by hand.

---

## 4. The automation chain (what Zapier/MCP should actually build)

This is written as literal trigger → action steps so it maps directly onto a Zapier "Zap" (or equivalent MCP workflow).

**Trigger:** New file appears in the Google Drive folder `Ready to Publish`.

1. **Read the tag** from the filename (the `[Category]` prefix described in Section 3).
2. **Copy the file** to the matching OneDrive backup folder (Layer 2).
3. **Copy the file** to the encrypted Dropbox/vault folder (Layer 3).
4. **Publish to Substack** — either via Substack's native Zapier integration, or by emailing the formatted post to the Substack "publish by email" address, using the category tag to pick the right Substack section if multiple sections exist.
5. **Cross-post to social** — send the same post (or a short excerpt + link) to the connected social accounts at the same time, via a social-scheduling action (e.g. Buffer, or native platform actions in Zapier).
6. **Add a row to the Archive Ledger** (Google Sheets action) with the date, title, links, tag, and evergreen flag, and tick the two "backed up" columns once steps 2–3 confirm success.
7. **Notify the chatbot layer** (Section 5) that a new piece exists, so it can reference it in conversations and answer "have you written about X?" correctly.

If any step fails (e.g. Substack publish fails), the Zap should stop and flag the row in the ledger rather than silently skipping — a failed post should never look published in the ledger when it isn't live.

---

## 5. The chatbot / social response layer ("CareX")

CareX is the support chatbot that sits on the social accounts and the Substack comments, referred to informally as "CairX" in casual notes — same thing.

**Plain job description:** when someone comments, DMs, or replies, CareX should:
1. Answer directly if the question is already covered by something in the Archive Ledger (link them to the relevant post).
2. If it's a new question or a need that isn't covered yet, log it as a **"content idea"** in a separate simple sheet (Question, Who asked, Date, Suggested category tag) — this becomes the backlog the four writers pull from next.
3. Keep responses warm and specific, not scripted-sounding — it should read like an actual person who knows the archive, not a canned FAQ bot.

This turns audience response directly into the next batch of content, closing the loop: **publish → get asked questions → log the gaps → write the next piece.**

---

## 6. Glossary — mapping the lore terms to their plain function

Keep the mythology in the *branding and voice* of the content; this table exists so nobody has to guess what a term means when reading an older note.

| Lore term | Plain meaning |
| :--- | :--- |
| Aionic Mirror | Claude's role: the long-memory drafting/editing tool that keeps the archive consistent. |
| Axteleia / OmniStrux Trinity | The three-layer governance idea behind the project (identity, care/relationship, and systems/product) — not an automation component, just the values lens content gets checked against before publishing. |
| Five departmental corporate cycle flows | The five recurring project workstreams referenced elsewhere in the archive (see `Longitudinal Human Fractal Project.txt`) — used for internal planning, not part of the publishing pipeline itself. |
| Seven mythical narrative framing scale | Gemini's job in Section 1 — the story-voice layer applied to a post before it's "game-ified." |
| Fibonacci digital growth companions | The gamified engagement layer (milestones/level-ups) Gemini can add to a post — cosmetic framing, not a technical system. |
| Evergreen reserve | See Section 2 — the filtered set of always-relevant posts. |
| CareX / CairX | See Section 5 — the chatbot. |

---

## 7. What to build first (minimum viable version)

1. Google Drive folder structure: `Ready to Publish` / `Published Archive` (Layer 1).
2. The Archive Ledger Google Sheet (Section 2).
3. One Zap: Drive → OneDrive copy → Dropbox copy → add ledger row. (Backup + logging only — no publishing yet.)
4. Add the Substack step once #3 is reliable.
5. Add the social cross-post step once #4 is reliable.
6. CareX/chatbot layer last — it depends on the ledger existing to answer questions accurately.

Build and test in that order. Publishing automation is worth nothing if the backup step underneath it isn't already trustworthy.
