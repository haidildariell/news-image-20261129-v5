# Test evidence — news-image-20261129 v5

Run: 30 Nov 2026, 15:26–15:50 WIB. Command: `python3 main.py` from the repo dir.

## Local run (final)
- Output: `/output/entry.png` + local `entry.png`
- Dimensions: 1024×1024 px (asserted in code, verified with PIL)
- File size: 191.197 bytes (target < ~500 KB — PASS)
- Story count: 39 total = 12 hero cards + 27 also-on items
  (timeline 8 events, day-in-numbers 8 figures, map points 12 — all from
  the same 29 Nov 2026 story set)
- All 39 stories are dated 29 Nov 2026 per
  `~/workspace/makefun/news-image-20261129-stories.md`
  (every item first reported/published 29 Nov 2026; no per-card dates
  printed, only the edition date in header/footer).

## Layout checks (programmatic)
- Also-on overflow: NONE — every lead+rest measured with the real
  embedded fonts fits its 322 px column (7 items shortened to fit).
- Section asserts pass (also-on ends y=862, map/footer inside canvas).

## Visual QA (3 rounds, full-image + zoom crops)
- Round 1 fixes: numbers label/row collision, SOURCE overlapping card
  body, header "12 regions" → "7 regions", legend chip overflow,
  also-on truncation.
- Round 2 fixes: also-on truncation math (bold lead measured properly),
  map-dot jitter for Tehran/Lusail (near-identical longitude).
- Round 3 (final): clean — no overlaps, no "..." truncation, all 12 map
  dots distinct and numbered, legend + map key fit inside panels.

## Self-contained + read-only simulation
- Standalone: `main.py` copied ALONE to an empty dir, run from /tmp —
  exit 0, `/output/entry.png` written (191.197 bytes, identical).
  Proves zero external file reads (fonts are base64-embedded, parsed
  from memory).
- Read-only repo: full repo copied to a temp dir, `chmod -R a-w`,
  run from /tmp — exit 0, `/output/entry.png` written. Local copy is
  best-effort try/except and never blocks the /output write.
