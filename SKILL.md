---
name: social-link-knowledge-extractor
description: >-
  Multi-platform knowledge distillation skill for YouTube, TikTok, and Facebook links.
  Extracts transcripts, captions, metadata, and descriptions via zero-install uvx yt-dlp
  (with faster-whisper / Gemini multimodal fallbacks), mines mentioned GitHub repositories,
  tools, and commands, and synthesizes actionable, reusable knowledge notes or skill blueprints.
---

# Social Link Knowledge Extractor (SKILL.md)

Turns raw **YouTube**, **TikTok**, and **Facebook** video/post URLs into structured, high-signal engineering and domain knowledge. Eliminates passive watching by extracting transcripts, verifying mentioned GitHub repos and tools, distilling actionable takeaways, and persisting reusable notes.

---

## 1. Core Operating Philosophy (5 Laws of Signal Distillation)

1. **Signal Over Noise (BLUF First):** Strip creator fluff, sponsor reads, engagement bait, and repetition. Lead with a 2–3 sentence executive takeaway.
2. **Zero-Install Extraction First:** Default to `uvx yt-dlp` (metadata + auto/manual subtitles) and `uvx youtube-transcript-api` — zero permanent environment pollution. Fall back to audio extraction (`ffmpeg`) + local transcription (`uvx faster-whisper`) or `gemini-api` YouTube/video analysis only when native captions are unavailable.
3. **Entity & Repo Mining:** Actively hunt for every GitHub repository (`owner/repo`), CLI tool, library, framework, paper, API, or command mentioned in speech, captions, video description, or on-screen text — and verify GitHub repos via `gh repo view` / web search before recommending them.
4. **Zero-Hallucination Grounding:** Never invent facts, repo names, or commands not present in the extracted transcript/metadata. Explicitly mark `[Unverified / Not in transcript]` if audio is unclear or platform access is restricted.
5. **Reusable Knowledge Output:** Format every extraction so it can be immediately applied (copy-paste commands, workflow steps, repo evaluation table) or handed off to `meta-skill-synthesizer` if the content warrants a new skill.

---

## 2. Five-Stage Distillation Pipeline

```text
[User URL: YouTube / TikTok / Facebook]
                 │
                 ▼
┌───────────────────────────────────────────────────────────┐
│ Stage 1: Platform Classification & Tool Readiness Gate    │ ── Detect platform, check uv/ffmpeg/gh; pick optimal extractor
└───────────────────────────────────────────────────────────┘
                 │
                 ▼
┌───────────────────────────────────────────────────────────┐
│ Stage 2: Metadata, Description & Transcript Ingestion     │ ── uvx yt-dlp --dump-json + subtitles; Whisper/Gemini fallback
└───────────────────────────────────────────────────────────┘
                 │
                 ▼
┌───────────────────────────────────────────────────────────┐
│ Stage 3: Repo, Tool & Knowledge Entity Mining             │ ── Extract GitHub repos, tools, commands, concepts; verify live
└───────────────────────────────────────────────────────────┘
                 │
                 ▼
┌───────────────────────────────────────────────────────────┐
│ Stage 4: Structured Synthesis & Applicability Assessment  │ ── BLUF, Core Learnings, Verified Repos, Actionable Playbook
└───────────────────────────────────────────────────────────┘
                 │
                 ▼
┌───────────────────────────────────────────────────────────┐
│ Stage 5: Persistence & Skill Handoff (Optional)           │ ── Save clean Markdown note; clean scratch media; offer skill forge
└───────────────────────────────────────────────────────────┘
```

---

## 3. Detailed Stage Breakdown

### Stage 1: Platform Classification & Readiness Gate
- **YouTube (`youtube.com`, `youtu.be`, `youtube.com/shorts/`):** Fastest path — `uvx yt-dlp --skip-download --write-auto-sub --write-sub --sub-langs "en,vi" --dump-json` or `uvx youtube-transcript-api`.
- **TikTok (`tiktok.com`, `vm.tiktok.com`, `vt.tiktok.com`):** Use `uvx yt-dlp --dump-json --write-subs --write-auto-subs`; if no captions exist, download lightweight audio (`-x --audio-format mp3`) to a scratch folder and transcribe via `uvx faster-whisper`.
- **Facebook (`facebook.com/watch`, `fb.watch`, `facebook.com/reel`, public posts):** Use `uvx yt-dlp --dump-json` for public video/reels; if login-gated or text-only post, report the exact access limitation clearly (never bypass authentication walls or CAPTCHAs) and ask the user to paste the caption/transcript or export cookies locally if they own the session.

### Stage 2: Ingestion & Cleaning
Run commands from `references/extraction-recipes.md`:
1. Capture **Title, Creator, Upload Date, Duration, Description, Hashtags, Links** from metadata JSON.
2. Clean `.vtt` / `.srt` subtitles: strip timestamps, HTML tags, and duplicate rolling lines to maximize token efficiency.
3. If audio transcription is required, run in a temporary scratch directory and **delete all downloaded media/subtitle files** after extraction (Zero-Junk rule).

### Stage 3: Repo, Tool & Concept Mining
Scan the cleaned transcript + description for:
- **GitHub Repositories & Open-Source Projects:** Verify existence, star count, license, and maintenance status via `gh repo view <owner/repo>` or web search.
- **Tools, Libraries & Models:** Capture exact package names, install commands (`uvx`, `npx`, `cargo`, `winget`), and version caveats.
- **Techniques & Workflows:** Distill mental models, prompts, architectures, and step-by-step procedures.

### Stage 4: Standard Synthesis Output Format
Always deliver the distilled output in this compact, high-density structure:
1. **BLUF (2–3 sentences):** Core value of the video/post and whether it is worth acting on.
2. **Source Metadata:** Platform, Title, Creator, Date, URL.
3. **Key Learnings & Concepts:** Concise bullet points grouped by theme (zero fluff).
4. **Extracted Repositories, Tools & Resources Table:** `Name | Type | Link / Command | Stars / Status | Practical Use`.
5. **Actionable Playbook ("How to Use This Now"):** Concrete steps, commands, or integration ideas for the user's current stack.
6. **Knowledge Reuse Decision:** Recommend whether to (a) archive as a reference note, (b) adopt a specific tool/repo, or (c) synthesize into a new Agent Skill.

### Stage 5: Persistence & Cleanup
- When requested (or for high-value technical findings), save a clean Markdown note (YAML frontmatter + structured synthesis) into the workspace's designated notes/learnings directory.
- Delete all temporary `.mp3`, `.mp4`, `.vtt`, `.srt`, and `.info.json` scratch files before finishing.

---

## 4. Non-Negotiable Constraints & Guardrails

- **Respect Platform Access Boundaries:** Never attempt to bypass login walls, private account permissions, or CAPTCHAs. If a Facebook/TikTok link is private or geo-blocked, report the block clearly and offer fallback input (pasted transcript/summary).
- **Zero Media Clutter:** Never leave downloaded video/audio/subtitle files in the project repository.
- **No Unverified Repo Claims:** Verify extracted GitHub URLs before recommending `git clone` or installation; flag unverified or low-trust scripts.
- **100% English Skill Deliverables & Sole Author Git Policy:** Keep skill files in English and enforce single-author commits with zero `Co-authored-by:` trailers.

---

## 5. Pre-Flight Verification Checklist

See `checklists/knowledge-extraction-audit.md` before finalizing any extraction.
