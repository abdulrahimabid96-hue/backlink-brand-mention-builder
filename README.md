# Backlink & Brand Mention Builder: White-Hat SEO & GEO

**An end-to-end `SKILL.md` agent workflow for Claude Code, Claude Cowork, Cursor, Codex CLI, Gemini CLI, ChatGPT, and Grok Bot.**

[![Get on Agensi.io](https://img.shields.io/badge/Agensi.io-Install%20Skill%20(%2410)-blue?style=for-the-badge)](https://www.agensi.io/skills/backlink-brand-mention-builder-white-hat-seo-geo)
[![Watch Demo](https://img.shields.io/badge/Loom-Watch%203--Min%20Demo-purple?style=for-the-badge)](https://www.loom.com/share/82149ec3e74a474d8ce423c5c7857d87)

Most AI SEO tools stop at scraping prospect lists or generating generic email templates. **Backlink & Brand Mention Builder** executes the entire white-hat backlink and AI citation (GEO / AISEO) lifecycle—from one-time client intake and publication-ready guest post writing to human-approved outreach and logged-out link verification.

---

## Quick Links

- **Single-User Access ($10 one-time on Agensi.io):** [Install via Agensi Marketplace & MCP](https://www.agensi.io/skills/backlink-brand-mention-builder-white-hat-seo-geo)
- **3-Minute Product Walkthrough:** [Watch the Loom Video Demo](https://www.loom.com/share/82149ec3e74a474d8ce423c5c7857d87)
- **Agency Perpetual License ($1,000 one-time for raw 8-file `.zip`):** [Message on LinkedIn](https://www.linkedin.com/in/abdulrahimabid/) for unlimited internal team & multi-client deployment.

---

## Why Both Backlinks & Brand Mentions Matter

- **Google Off-Page Rankings:** Relevant, editorial backlinks remain the primary authority signal that moves competitive pages onto page one.
- **LLM & AI Search Citations:** Contextual brand mentions across trusted directories, review hubs, listicles, and community threads determine whether **ChatGPT, Perplexity, Gemini, and Google AI Overviews** recommend your brand.

---

## How the 5-Stage Workflow Operates

1. **Learn (One-Time Intake):** Captures brand positioning, products, locations, competitors, approved facts, and banned words locally in `intake.yaml`. Never hallucinates brand facts and **never stores passwords**.
2. **Research & Score:** Finds competitor referring-domain gaps, lost links, and third-party pages cited by AI assistants—filtering out link farms, PBNs, and zero-traffic spam.
3. **Write, Plan & Build:** Writes publication-ready guest posts, listicles, and journalist PR quotes matched to target site guidelines; fills industry directories, local listings, and software review profiles field by field; uploads videos/docs; and drafts rule-checked Quora/Reddit responses.
4. **Publish (Human-in-the-Loop Gates):** Automatically pauses for explicit human approval before sending any email and hands screen control back for CAPTCHAs, 2FA, or logins.
5. **Verify & Track:** Runs a deterministic Python script (`scripts/verify_link.py`) **while signed out** to confirm every live link, `dofollow`/`nofollow` status, and `noindex` tag before logging wins in a multi-sheet campaign tracker.

---

## 8-File Modular Architecture

| File | Role in the Workflow |
| :--- | :--- |
| `SKILL.md` | Master orchestration playbook governing intake, competitor/AI-citation audits, anchor-text safety, execution playbooks, and human-approval gates. |
| `article-writing.md` | Dedicated editorial writing playbook for crafting publication-ready guest posts, listicles, journalist PR quotes, and community contributions. |
| `intake-form.md` | One-time business and competitor discovery framework saved locally as `intake.yaml` (zero password storage). |
| `site-catalog.md` | Categorized seed database of journalist platforms, industry directories, and review sites with live status and free-tier notes. |
| `templates.md` | Contextual guest-post, unlinked mention, and follow-up outreach templates built to be customized per recipient. |
| `tracker-schema.md` | Multi-sheet tracker structure covering directory listings, brand mentions, outreach, AI visibility, and campaign metrics. |
| `lessons-log.md` | Running log of campaign mistakes and operational guardrails seeded from live runs. |
| `scripts/verify_link.py` | Python verification script that checks live target URLs while logged out for link existence, `dofollow`/`nofollow` attributes, and `noindex` status. |

---

## Example Output Preview

When invoked with a prompt like:
> *"Build backlinks and brand mentions for my company. Free placements only, nothing gets sent without my approval, and start with do-follow links."*

The agent generates:
- **Prioritized Placement Table:** Ranked directories, startup databases, and review sites with live logged-out verification status.
- **Competitor Link-Gap Audit:** Exact roundups, resource pages, and comparison lists linking to competitors that you are missing.
- **Approval-Gated Outreach Drafts:** Tailored pitches held in queue until you approve sending.
- **Anchor-Text Distribution Plan:** Balanced branded, bare-URL, and descriptive anchors to avoid over-optimization.

See [`examples/sample-intake.yaml`](examples/sample-intake.yaml) for how brand rules and banned words are structured locally.

---

## Installation & Usage

1. Visit the **[Backlink & Brand Mention Builder listing on Agensi.io](https://www.agensi.io/skills/backlink-brand-mention-builder-white-hat-seo-geo)** ($10 one-time).
2. Connect your preferred agent (**Claude Code, Cursor, Codex CLI, Gemini CLI, ChatGPT, or Grok Bot**) via Agensi MCP or your Agensi account.
3. Ask your agent to run the one-time intake for your domain to generate `intake.yaml` and your 90-day off-page & GEO plan.
