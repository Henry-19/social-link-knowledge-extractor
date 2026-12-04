# Knowledge Extraction Audit Checklist

- [ ] **Deduplicated Input:** URLs normalized and checked against `reports/processed_links.md` before fetching.
- [ ] **Platform & Metadata Captured:** Source platform, title, creator, resolved URL, and top/pinned comment caveats recorded accurately.
- [ ] **Transcript & Visuals Grounded:** Summary strictly grounded in extracted captions, slides, frames, or transcripts — zero fabricated claims.
- [ ] **Repos & Tools Verified:** Every mentioned GitHub repo verified for existence, license, security, and hidden API/GPU costs (or tagged `[Unverified]`).
- [ ] **3-Way Triage Applied:** Each finding cleanly routed to `REJECT`, `TOOLBOX` (`reports/toolbox.md`), or `INTEGRATE` (surgical `SKILL.md` update without rule conflicts).
- [ ] **Ledger & Sync Complete:** `reports/processed_links.md` and `reports/learnings.md` updated; runtime synced and dual-repo published with sole-author commits.
- [ ] **Zero-Junk Cleanup:** All temporary `.mp3`, `.mp4`, `.vtt`, `.srt`, and `.json` scratch files deleted.
