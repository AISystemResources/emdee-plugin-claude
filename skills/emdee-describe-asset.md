---
name: emdee-describe-asset
description: |
  Polymorphic describer for EMDEE asset sidecars (images, videos, audio, PDFs).
  Use whenever you encounter a vault doc under `assets/**` (or legacy `IMAGES/**`
  / `images/**`) whose summary is `_description pending_` or whose title looks
  like an upload timestamp (`IMAGE-14-19-31`, `VIDEO-2026-08-13-...`,
  `AUDIO-14-19-31`, `DOC-2026-08-13-...`). One skill, four routes — dispatches
  on the sidecar path prefix (or `asset_type` frontmatter, if set) and runs the
  right describer. Supersedes `emdee-describe-image` — that skill is kept as an
  alias for one release.
---

# emdee-describe-asset — polymorphic asset describer

When you see an EMDEE asset sidecar that hasn't been described yet, run this workflow. Pure `emdee` CLI (plus one per-type analysis step) — no MCP calls. Every command routes through the authenticated cloud vault via `--remote`.

Trigger phrases: **"describe this asset"**, **"describe this image"**, **"describe this video"**, **"describe this audio"**, **"describe this document"** — all route to this skill. The image path is the same as the legacy `emdee-describe-image` skill, so existing muscle memory keeps working.

## Trigger patterns

Any vault doc where:

- Path matches `assets/images/**/*.md`, `assets/videos/**/*.md`, `assets/audio/**/*.md`, `assets/documents/**/*.md`, OR the legacy `IMAGES/**/*.md` / `images/**/*.md`, AND
- Summary blockquote is exactly `_description pending_`, OR
- Title matches `IMAGE-\d{2}-\d{2}-\d{2}`, `PHOTO-\d{4}-\d{2}-\d{2}-.*`, `VIDEO-\d{2}-\d{2}-\d{2}`, `AUDIO-\d{2}-\d{2}-\d{2}`, `DOC-\d{4}-\d{2}-\d{2}-.*`, or any similar `YYYY-MM-DD-TS` upload stamp.

## Route detection (do this first)

1. `emdee get-doc --path <PATH> --remote --json --full` — pull the sidecar body.
2. Detect asset type in this priority order:
   1. **Frontmatter `asset_type` field** (if present): `image` | `video` | `audio` | `document`.
   2. **Sidecar path prefix**:
      - `assets/images/**` → image
      - `assets/videos/**` → video
      - `assets/audio/**` → audio
      - `assets/documents/**` → document
      - legacy `IMAGES/**` or `images/**` → image
   3. **Asset URL extension** (from the sidecar's `[binary](url)` link, if paths are ambiguous):
      - `.png/.jpg/.jpeg/.svg/.webp/.gif/.heic` → image
      - `.mp4/.mov/.webm/.mkv` → video
      - `.mp3/.wav/.ogg/.m4a/.flac` → audio
      - `.pdf` → document
3. If no route matches: STOP. Report `unrecognised asset type` and the sidecar path so the user can annotate manually.

Then jump to the matching describer section below.

---

## Route: image

Same behaviour as the legacy `emdee-describe-image` skill — kept identical so the 6 existing image docs re-run cleanly and idempotently.

### 1. Read the image

```bash
emdee get-image --doc-path <PATH> --out /tmp/emdee-asset.png --remote
```

Then read `/tmp/emdee-asset.png` — you'll see it as a visual content block and can describe what's in it.

### 2. Compose

- **Semantic title**, 3-6 words, UPPERCASE-with-HYPHENS. Subject, not container.
  - Good: `HANDSTAND-BALANCE-DRILL`, `AIDA-WORKSHOP-WHITEBOARD`, `KOBE-BRYANT-CAPS-SPEECH`
  - Bad: `PHOTO`, `IMAGE-OF-MAN-STANDING`, `image-14-19-31`
- **One-line summary**, 15-30 words: what it is, why captured, what it shows.

Skip to **Common: rename + patch** below.

---

## Route: video

### 1. Fetch the sidecar + asset URL

```bash
emdee get-doc --path <PATH> --remote --json --full
```

Extract the `[binary](url)` link from the body — that's the direct asset URL on Supabase Storage.

### 2. Analyse the video

Preferred tools (use whichever is available; degrade gracefully):

1. **Higgsfield `video_analysis_create` MCP tool** — pass the asset URL, wait via `jobs_wait`, then `video_analysis_status` to pull the summary + keyframes + timestamps.
2. **Fallback (no Higgsfield):** download the video (`curl -o /tmp/emdee-asset.mp4 <url>`), use `ffmpeg` to extract three keyframes — first (`00:00:00`), middle (`00:00:<duration/2>`), last (`00:00:<duration-1>`). Read each PNG as a visual content block. Compose from the three stills + filename hints.
3. **If neither works:** set summary to `> Video content — unable to analyse automatically; annotate manually.` and flag it in the user-facing report.

### 3. Compose

- **Semantic title**, 3-6 words, UPPERCASE-with-HYPHENS. Describe the subject + action (e.g. `MORNING-STANDUP-DEMO`, `KOBE-CAPS-SPEECH-2016`).
- **One-line summary**, 15-30 words: what the video shows, approximate duration, notable content or speakers.
- **Optional `## Timestamps` H2 section** (only if the analyser returned chapter marks): a 3-8 line bulleted list `- 00:00:12 — <event>`. Write this via `emdee patch-section` after the rename step; idempotent because `patch-section` replaces the section body wholesale.

Skip to **Common: rename + patch** below.

---

## Route: audio

### 1. Fetch the asset URL

Same as video — `emdee get-doc --path <PATH> --remote --json --full`, extract `[binary](url)`.

### 2. Transcribe

Preferred tools:

1. **OpenAI Whisper API** (`whisper-1`) via `curl -F file=@/tmp/emdee-asset.mp3 -F model=whisper-1 https://api.openai.com/v1/audio/transcriptions` — cheapest ($0.006/min), English default.
2. **Anthropic multimodal audio** (if the current session's model accepts `audio/mpeg` content blocks): download the file, attach, ask for a speaker-labelled transcript.
3. **Fallback:** if no transcription tool is available, set summary to `> Audio content — unable to transcribe automatically; annotate manually.` and flag in report.

### 3. Compose

- **Semantic title**, 3-6 words, UPPERCASE-with-HYPHENS. Speaker + topic (e.g. `EDMUND-VOICEMEMO-VAULT-VISION`, `PODCAST-AI-COPYRIGHT-DEBATE`).
- **One-line summary**, 15-30 words: who's speaking, topic, key claim.
- **Optional `## Transcript` H2 section** with the full text (speaker labels if detectable, otherwise plain paragraphs). Write via `emdee patch-section` after the rename step.

Skip to **Common: rename + patch** below.

---

## Route: document (PDF)

**Note (SPR-206):** proper PDF text extraction via `pdf-parse` is scheduled for SPR-206. Until then this route runs in best-effort mode.

### 1. Fetch the asset URL

Same pattern — `emdee get-doc --path <PATH> --remote --json --full`, extract `[binary](url)`.

### 2. Extract text

Preferred tools:

1. **Claude's Read tool** on the downloaded PDF (`curl -o /tmp/emdee-asset.pdf <url>` then `Read /tmp/emdee-asset.pdf`) — handles text-native PDFs directly.
2. **Fallback (`pdftotext`):** `curl -o /tmp/emdee-asset.pdf <url> && pdftotext /tmp/emdee-asset.pdf -` if the CLI utility is installed.
3. **Bail:** if neither works, set summary to `> PDF text extraction not yet implemented — see SPR-206.` and flag in report. This is the actionable-error path from the sprint spec.

### 3. Compose

- **Semantic title**, 3-6 words, UPPERCASE-with-HYPHENS. Document subject (e.g. `TERMS-OF-SERVICE-2026`, `SPRINT-205-DESIGN-DOC`).
- **One-line summary**, 15-30 words: doc type, author/source if evident, main claim or purpose.
- **Optional `## Key excerpts` H2 section** with 3-5 short pulled quotes (each ≤ 25 words). Write via `emdee patch-section` after the rename step.

Continue to **Common: rename + patch** below.

---

## Common: rename + patch (all routes)

### A. Rename to the semantic title

```bash
emdee rename-doc --old-path <PATH> --new-title <TITLE> --remote
```

Atomically rewrites the H1, moves the file (default: same folder, `<TITLE>.md`), and updates every `[[<old title>]]` wiki-link across the vault.

### B. Get the fresh preamble hash

```bash
emdee get-doc --path <NEW-PATH> --remote --json
```

Take `preamble.content_hash` from the response.

### C. Replace the summary blockquote

```bash
emdee patch-preamble --path <NEW-PATH> \
  --body "> <your 15-30 word summary>" \
  --expected-hash <hash> --remote
```

### D. (Optional) Write the type-specific H2 section

For video (`## Timestamps`), audio (`## Transcript`), or document (`## Key excerpts`), first fetch the fresh section hash:

```bash
emdee get-doc --path <NEW-PATH> --remote --json
```

Grab the target section's `content_hash`, then:

```bash
emdee patch-section --path <NEW-PATH> \
  --heading "Timestamps" \
  --body "<bulleted content>" \
  --expected-hash <hash> --remote
```

`patch-section` **replaces** the section body wholesale — that's why this workflow is idempotent. Re-running on an already-described sidecar refreshes the description; it does not append.

---

## Idempotency

Every write verb above is a replace, not an append:

- `rename-doc` is a no-op if the doc already has the target title.
- `patch-preamble` overwrites the blockquote.
- `patch-section` overwrites the section body.

Running the skill twice on the same sidecar yields the same doc, not a doubled one. If you're re-running to refresh a stale description, that's the intended path.

## Batch mode

If several assets need describing:

```bash
emdee list-docs --prefix "assets/" --remote --format text | \
  xargs -I{} emdee get-summary --path {} --remote --format text
```

Filter for `_description pending_` in the output, then run the appropriate route per sidecar. Cap at 20 per batch — signal density is high but ambiguous shots (or noisy audio) compound at scale.

## Failure modes

- **Title collision** — `rename-doc` returns `title_conflict`. Pick a more specific title (add a subject qualifier or date).
- **`_description pending_` was already replaced** — someone else already ran this. `emdee get-doc` will show the new summary; skip.
- **Analyser unavailable** (Higgsfield MCP not configured, no Whisper key, `pdftotext` missing, etc.) — take the graceful-degrade path documented in each route. Never silently skip; always leave an actionable marker in the summary and flag it in the final report.
- **Asset URL 404** — the sidecar's `[binary](url)` link points nowhere. Report the sidecar path and skip; the user needs to re-upload.

## What to report at the end

For each asset processed:

```
<old-path> → <new-path>
  type: <image|video|audio|document>
  title: <TITLE>
  summary: <one-line>
  extras: <Timestamps|Transcript|Key excerpts written | none>
  status: ok | fallback-used | manual-annotation-needed
```

So the user can sanity-check without opening each doc.
