# Multi-Platform Extraction Recipes (Zero-Install `uvx`)

Always run extraction inside a temporary scratch directory (e.g., `$env:TEMP\link-extract`) and remove scratch files after synthesis.

## 1. Extract Metadata JSON (YouTube, TikTok, Public Facebook)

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

## 2. Extract Subtitles / Auto-Captions (No Video Download)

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

## 3. Audio-Only Fallback + Local Whisper Transcription (When No Captions Exist)

```powershell
uvx yt-dlp -x --audio-format mp3 --audio-quality 5 -o "$env:TEMP\audio.%(ext)s" "<URL>"
uvx --from faster-whisper python -c "from faster_whisper import WhisperModel; m = WhisperModel('base', compute_type='int8'); segs, _ = m.transcribe(r'$env:TEMP\audio.mp3'); print('\n'.join(s.text.strip() for s in segs))"
```

## 4. Verify Extracted GitHub Repositories

```powershell
gh repo view <owner>/<repo> --json nameWithOwner,stargazerCount,licenseInfo,pushedAt,description,url
```

## 5. Mandatory Scratch Cleanup

```powershell
Remove-Item -Force -ErrorAction SilentlyContinue "$env:TEMP\meta.json", "$env:TEMP\clip.*", "$env:TEMP\audio.*"
```
