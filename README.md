# Social Link Knowledge Extractor

Multi-platform knowledge distillation and skill-evolution engine for **YouTube**, **TikTok** (videos & `/photo/` carousels), and **Facebook** (Reels, Videos, share links). Combines **Browser Subagent batch inspection** (captions, all carousel slides, top/pinned comments) with zero-install `uvx yt-dlp` / `faster-whisper` fallbacks, independent repo/security verification, 3-way anti-bloat triage, and deduplication tracking.

## Installation

```bash
npx skills add Henry-19/social-link-knowledge-extractor -g
```

## Directory Structure

```text
social-link-knowledge-extractor/
├── SKILL.md                                     # 6-stage hybrid batch-to-skill pipeline
├── README.md                                    # Usage guide & extraction matrix
├── references/
│   └── extraction-recipes.md                    # Browser batch prompt, ledger schema, yt-dlp & Whisper recipes
└── checklists/
    └── knowledge-extraction-audit.md            # Pre-flight verification & triage gate
```

## Supported Platforms & Extraction Strategy

| Platform | Primary Extraction | Fallback |
| :--- | :--- | :--- |
| **YouTube / Shorts** | `uvx yt-dlp` subtitles + description JSON (`en`, `vi`) | `uvx youtube-transcript-api` or `faster-whisper` |
| **TikTok (Video & `/photo/`)** | Browser Subagent batch (5–9 links): all carousel slides + captions + top comments | `uvx yt-dlp` audio `-x` + `uvx faster-whisper` (spoken-only videos) |
| **Facebook (Reels / Watch)** | Browser Subagent batch (5–9 links): expanded captions + key frames + *All Comments* | `uvx yt-dlp` metadata JSON (public) or user-authenticated session |
