---
name: social-link-knowledge-extractor
description: >-
  Multi-platform knowledge distillation and skill-evolution engine for YouTube, TikTok, and
  Facebook links. Supports hybrid batch extraction (Browser Subagent for carousels/comments +
  uvx yt-dlp/faster-whisper fallback), independent repo/security verification, 3-way anti-bloat
  triage, deduplication tracking, and surgical skill upgrades.
---

# Social Link Knowledge Extractor v2 (SKILL.md)

Turns **YouTube**, **TikTok** (videos & `/photo/` carousels), and **Facebook** (Reels, Videos, share links) URLs into verified, high-signal engineering knowledge—and closes the loop by triaging findings into `reports/toolbox.md`, `reports/learnings.md`, or surgical `SKILL.md` upgrades without bloating the agent's context.

---

## 1. Core Operating Philosophy (6 Laws of Signal Distillation)

1. **Deduplicate Before Fetching:** Always sanitize URLs and check `reports/processed_links.md` first. Skip previously processed links and flag re-uploaded videos covering already-integrated repos.
2. **Hybrid Extraction (Right Tool per Platform):**
   - **Browser Subagent (batched 5–9 links):** Default for **TikTok** (`/video/` and multi-slide `/photo/` carousels) and **Facebook** (Reels/Watch), because `yt-dlp` cannot read multi-slide image text, expanded *"See more"* captions, or pinned/top comments where creators hide GitHub links and caveats.
   - **Zero-Install `uvx yt-dlp` / `faster-whisper` / `gemini-api`:** Default for **YouTube** and spoken-only short videos lacking on-screen text or captions.
3. **Independent Verification (Never Trust Video Hype):** Verify every mentioned `owner/repo`, license (MIT/Apache-2.0 vs. copyleft), star count, hidden API/GPU costs, and security/malware warnings via `gh repo view` or web search before recommending it.
4. **Anti-Bloat 3-Way Triage:** Never blindly install every trending repo. Classify each finding into **REJECT**, **TOOLBOX**, or **INTEGRATE** against existing skills and native platform capabilities.
5. **Surgical Upgrade Over Skill Sprawl:** Prefer upgrading an existing `SKILL.md` with durable methodology over creating a new skill. Create a new skill only when a genuine, non-overlapping capability gap exists.
6. **Respect Platform Boundaries & Zero-Junk Hygiene:** Never bypass login walls, 2FA, or CAPTCHAs—pause and ask the user to sign in or verify in the browser pane. Delete all temporary `.mp3`, `.mp4`, `.vtt`, and `.json` scratch files on exit.

---

## 2. Six-Stage Batch-to-Skill Distillation Pipeline

```text
[Raw URL(s) or Inbox List]
         │
         ▼
┌────────────────────────────────────────────────────────────────┐
│ Stage 1: Sanitize, Deduplicate & Batch (5–9 links/batch)       │
│  • Strip tracking noise/typos; check reports/processed_links.md│
└────────────────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────┐
│ Stage 2: Hybrid Extraction (Browser Subagent + yt-dlp Fallback)│
│  • Expand captions, traverse /photo/ slides, read top comments │
│  • Stop immediately on CAPTCHA / login wall                    │
└────────────────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────┐
│ Stage 3: Independent Verification (gh repo view / web search)  │
│  • Confirm repo existence, license, security, API/GPU costs    │
└────────────────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────┐
│ Stage 4: 3-Way Anti-Bloat Triage (Reject / Toolbox / Integrate)│
└────────────────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────┐
│ Stage 5: Surgical Integration & Deduplication Ledger Update    │
│  • Patch target SKILL.md(s), reports/toolbox.md, learnings.md, │
│    and append to reports/processed_links.md                    │
└────────────────────────────────────────────────────────────────┘
         │
         ▼
┌────────────────────────────────────────────────────────────────┐
│ Stage 6: Conflict Check, Runtime Sync & Dual-Repo Publish      │
│  • sync-skills.ps1 -> sole-author commit -> push -> publish    │
└────────────────────────────────────────────────────────────────┘
```

---

## 3. Detailed Stage Breakdown

### Stage 1: Sanitize, Deduplicate & Batch
1. Normalize URLs (strip trailing typos, collapse exact duplicates).
2. Check `reports/processed_links.md` (if present) to skip already-processed URLs.
3. Group unvisited URLs into batches of **5–9 links** per browser subagent run to avoid session timeouts and step-budget exhaustion.

### Stage 2: Hybrid Extraction
- **TikTok & Facebook (Browser Subagent):**
  - Dismiss non-blocking guest modals when public; if a login wall or CAPTCHA appears, **stop immediately** and report the blocked URL to the user.
  - Expand *"See more"* / *"Xem thêm"* on captions.
  - For TikTok `/photo/` carousels, click through **all slides** to capture every listed repo/tool.
  - Capture 2–4 representative video frames (do not loop endlessly on auto-playing reels).
  - Inspect pinned/top comments (on Facebook, switch to *"All comments"* / *"Tất cả bình luận"* when the creator says links are in the first comment) for GitHub URLs and real-world user caveats (token burn, conflicts, malware warnings).
- **YouTube & Spoken-Only Fallback (`uvx`):**
  - Run `references/extraction-recipes.md` (`uvx yt-dlp --skip-download --write-auto-sub --dump-json`, or `-x --audio-format mp3` + `uvx faster-whisper` when captions are missing).

### Stage 3: Independent Verification
Verify every extracted entity with `gh repo view <owner/repo>` or web search:
- Confirm exact `owner/repo` spelling, license, and active maintenance.
- Flag supply-chain risks (unsigned binaries, unverified `npm install` scripts), hidden costs (Veo3/GPU/token burn), and rule conflicts with existing skills.

### Stage 4: 3-Way Anti-Bloat Triage Matrix

| Decision | Criteria | Action |
| :--- | :--- | :--- |
| **REJECT** | Unsigned/Trojan-flagged binaries; duplicates native agent features; unverified DM/affiliate funnels; IP/copyright-risk cloning tools; conflicting harnesses. | Log reason briefly; do **not** install or add to skills. |
| **TOOLBOX** | Legitimate external CLIs, MCP servers, runtimes, or SaaS alternatives that cannot live inside a Markdown `SKILL.md`. | Record in `reports/toolbox.md` with repo URL, install command, use case, and cost/security caveats. |
| **INTEGRATE** | Durable, tool-agnostic engineering, UI/UX, FinOps, or media-pipeline methodology that closes a real gap. | Surgically update the best-fit `SKILL.md` (or forge a new skill only if no existing skill covers the domain). |

### Stage 5: Surgical Integration & Ledger Persistence
- Write all repository deliverables in **100% English**.
- Check `yagni-minimalist-architect` and `phase-state-governor` coexistence rules before adding new rules so directives never contradict each other.
- Append a concise summary to `reports/learnings.md` and record every processed URL + verdict in `reports/processed_links.md`.

### Stage 6: Runtime Sync & Dual-Repo Publish
1. Run `sync-skills.ps1 -SkipGitPull` to update local runtime skills.
2. Commit with **sole author** attribution (zero `Co-authored-by:` trailers) and run standalone `git push`.
3. Run `publish-public-skills.ps1 -Mode All -Push` to sync public Topic Bundle and Standalone repos (strictly excluding private meta-skills).

---

## 4. Non-Negotiable Guardrails & Pre-Flight Audit

- **Respect Platform Access Boundaries:** Never bypass login walls, private account permissions, or CAPTCHAs.
- **Zero Media Clutter:** Delete all temporary `.mp3`, `.mp4`, `.vtt`, `.srt`, and `.json` scratch files before finishing.
- **Zero-Hallucination Grounding:** Never invent repo names, URLs, or benchmark numbers not observed in extracted content or verified search output.
- Run `checklists/knowledge-extraction-audit.md` before finalizing.
