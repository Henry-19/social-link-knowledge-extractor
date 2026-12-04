# Multi-Platform Extraction Recipes (Hybrid Browser + `uvx`)

Always run CLI extraction inside a temporary scratch directory (e.g., `$env:TEMP\link-extract`) and remove scratch files after synthesis.

## 1. Browser Subagent Batch Prompt Template (TikTok & Facebook, 5–9 URLs)

Use this template when delegating a batch of TikTok/Facebook links to the `browser` subagent:

```text
Inspect the following <N> URLs one by one:
<numbered URLs>

Rules:
- Stop immediately and report if a login wall, 2FA, or CAPTCHA blocks viewing (never bypass).
- Expand "See more" / "Xem thêm" on captions.
- For TikTok /photo/ carousels, click through ALL slides.
- Capture 2–4 key video frames (do NOT loop endlessly).
- Check pinned/top comments (on Facebook, switch to "All comments" if needed) for GitHub links and user caveats.
Return item-by-item: Original URL, Resolved URL, Author, Full Caption, On-screen repos/tools/slides, Relevant comments/links, Status.
```

## 2. Deduplication Ledger Schema (`reports/processed_links.md`)

Append one row per processed URL after Stage 5:

```markdown
| Date | Platform | URL / ID | Creator | Key Entities / Repos | Decision (`INTEGRATE`/`TOOLBOX`/`REJECT`) |
```

## 3. Extract Metadata JSON via `uvx yt-dlp` (YouTube, TikTok, Public Facebook)

```powershell
uvx yt-dlp --skip-download --dump-json "<URL>" > "$env:TEMP\meta.json"
```

Extract key fields in PowerShell:
```powershell
$m = Get-Content "$env:TEMP\meta.json" -Raw | ConvertFrom-Json
[PSCustomObject]@{
    Platform    = $m.extractor_key
    Title       = $m.title
    Uploader    = $m.uploader
    UploadDate  = $m.upload_date
    DurationSec = $m.duration
    Description = $m.description
} | Format-List
```

## 4. Extract Subtitles / Auto-Captions (No Video Download)

```powershell
uvx yt-dlp --skip-download --write-sub --write-auto-sub --sub-langs "en,vi,en-orig" --sub-format "vtt/srt/best" -o "$env:TEMP\clip.%(ext)s" "<URL>"
```

Clean `.vtt` into deduplicated plain text:
```powershell
Get-Content "$env:TEMP\clip.*.vtt" |
    Where-Object { $_ -notmatch '^(WEBVTT|Kind:|Language:|\d{2}:\d{2}:|NOTE|\s*$)' } |
    ForEach-Object { ($_ -replace '<[^>]+>', '').Trim() } |
    Select-Object -Unique
```

## 5. Audio-Only Fallback + Local Whisper Transcription (When No Captions Exist)

```powershell
uvx yt-dlp -x --audio-format mp3 --audio-quality 5 -o "$env:TEMP\audio.%(ext)s" "<URL>"
uvx --from faster-whisper python -c "from faster_whisper import WhisperModel; m = WhisperModel('base', compute_type='int8'); segs, _ = m.transcribe(r'$env:TEMP\audio.mp3'); print('\n'.join(s.text.strip() for s in segs))"
```

## 6. Verify Extracted GitHub Repositories

```powershell
gh repo view <owner>/<repo> --json nameWithOwner,stargazerCount,licenseInfo,pushedAt,description,url
```

## 7. Mandatory Scratch Cleanup

```powershell
Remove-Item -Force -ErrorAction SilentlyContinue "$env:TEMP\meta.json", "$env:TEMP\clip.*", "$env:TEMP\audio.*"
```
