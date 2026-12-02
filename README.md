# Social Link Knowledge Extractor

Multi-platform knowledge distillation skill for **YouTube**, **TikTok**, and **Facebook** links. Extracts transcripts, captions, and descriptions using zero-install `uvx yt-dlp` (with local `faster-whisper` fallback), mines mentioned GitHub repositories, tools, and commands, and synthesizes actionable, reusable knowledge notes.

## Installation

```bash
npx skills add Henry-19/social-link-knowledge-extractor -g
```

## Directory Structure

```text
social-link-knowledge-extractor/
├── SKILL.md                                     # 5-stage distillation pipeline
├── README.md                                    # Usage guide & architecture
├── references/
│   └── extraction-recipes.md                    # yt-dlp, VTT cleaning & Whisper commands
└── checklists/
    └── knowledge-extraction-audit.md            # Verification gate checklist
```

## Supported Platforms

| Platform | Primary Extraction | Fallback |
| :--- | :--- | :--- |
| **YouTube / Shorts** | `uvx yt-dlp` subtitles + description JSON (`en`, `vi`) | `uvx youtube-transcript-api` or `faster-whisper` |
| **TikTok** | `uvx yt-dlp` metadata JSON + auto-captions | Audio-only `-x` + `uvx faster-whisper` |
| **Facebook Reels / Watch** | `uvx yt-dlp` metadata JSON (public videos) | Audio-only `-x` + `uvx faster-whisper` (or user-provided text if login-gated) |
