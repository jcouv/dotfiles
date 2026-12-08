# ebook-to-audiobook: reference details

Values below are example starting points. Measure and adapt them for the selected engines, hardware, book, and listener preferences.

## Resource and capacity planning

- **Model storage and accelerator memory:** TTS model files and caches are usually measured in gigabytes and can reach tens of gigabytes for larger or multiple models. As a rough weights-only estimate, 1 billion parameters require about 2 GB at 16-bit precision, 4 GB at 32-bit, or about 0.5–1 GB at 4–8-bit; vocoders, text components, and other files add to disk use. Runtime accelerator memory also needs working buffers and other components, so the model download size is not a sufficient VRAM estimate. Check the selected engine's requirements and measure peak use on the target machine, leaving headroom.
- **Rendering time:** measure real-time factor (RTF) on a representative sample: `RTF = render time ÷ generated audio duration`. An RTF of 1 means one hour of audio takes about one hour to render; 0.5 takes about 30 minutes, and 2 takes about two hours. Estimate the first-pass render as `book duration × measured RTF`, then add time for retries, checks, voice design, and assembly based on the pilot.
- **Mastered audio size:** for constant-bitrate audio, estimate decimal megabytes as `bitrate (kbps) × duration (seconds) ÷ 8,000`. For mono MP3, 64 kbps is about 29 MB per audio hour, 96 kbps about 43 MB/hour, and 128 kbps about 58 MB/hour. A 96 kbps master therefore needs roughly 43 GB for 1,000 audio hours, before small metadata and container overheads. Other codecs and variable bitrates differ.
- **Working storage:** budget separately for model files/caches, temporary and retained takes, accepted per-segment audio, and published masters. Retaining one accepted processed segment per unit plus timing metrics makes targeted patches possible without rerendering a chapter; failed candidates can follow a shorter retention policy. Temporary audio can take much more space than the final compressed book, especially when several candidate takes or uncompressed intermediates are kept. Measure a pilot job and extrapolate from its retention policy.
- Record accelerator memory and speed for each selected engine. Keep model caches and temporary takes on storage with enough capacity and suitable throughput. Choose the runtime environment supported by the host machine.

## Engine and analysis capabilities
| Role | Capability to look for |
|---|---|
| Voice design | Create a voice from a text description, or from a rendering instruction when supported |
| Rendering | Clone a short reference, follow per-line delivery instructions, and preserve text accurately |
| Speech recognition | Transcribe generated audio for word-level checks |
| Pronunciation analysis | Recognize phonemes or otherwise check tricky names |
| Speaker similarity | Compare voice embeddings across references and rendered lines |
| Pitch analysis | Estimate median pitch over sufficiently long speech samples |

Tune each engine's generation settings using controlled auditions; record the selected values in the project configuration rather than treating example settings as universal.

## Render units
- One unit per dialogue line / narration paragraph; split > 60 words at sentence ends. A “take” is a candidate for one unit/line; the chapter output is normally one final assembled MP3, not multiple full-chapter takes.
- Instruction: `"<voice tag>[, with <accent>]. Delivery: <cue>."`; narrator: `"<narrator tag>. Delivery: <mood>."`.
- Deterministic seed (current): `base = sha256(json{unit id, speaker, voice, tts text, instruction, reference file, reference text})[:4 bytes] mod (2^31 − 1e6) + 1`; `seed = base + attempt × 10000 + (round − 1)`. `attempt` advances on every manual reset. Seed all RNGs (python, numpy, torch, cuda).
- Earlier version (replaced): `round × 100000 + unit index in the job`. It depended on job composition, so the same line got different seeds in different jobs.

## Pass/fail check per take
- Word errors after name-tolerant normalization (known invented names count as matches if close; ok/okay etc. canonicalized).
- Allowed errors: 0 for ≤ 3 words; else `1 + floor(0.06 × words)`; +2 for lines with stutters (`m-m`) or broken-off dashes.
- Duration sanity: `words / 6.5 ≤ dur ≤ max(3.5, words / 1.1 + 1.5)` seconds.
- Name check (tricky names only): IPA regex on the phoneme recognizer output, using a project-specific pronunciation pattern.
- Up to 5 rounds; pick the best take (fewest errors, then highest similarity to the reference).

## QA flags (after assembly)
- Per voice (≥ 5 lines): flag a line if similarity < voice median − 0.06, or F0 differs from the voice median by > 30 %.
- Also flag: name-check failures and lines that never passed.
- Similarity is unreliable for clips < ~1.5 s → short speech tags and interjections are mostly false alarms.
- Flag counts can be high even when the audio is usable; triage by flag type and listen to representative examples. Compare each voice with its own reference and treat the measurements as screening signals, not final judgments.
- Casting-round guide: similarity to own reference ≥ 0.90 is healthy; pairwise similarity between *different* voices ≥ ~0.95 deserves an ear test.

## Post-processing and assembly
- Lead trim; tail-artifact trim: 20 ms frames, threshold peak − 35 dB, remove a burst ≤ 0.4 s that follows a gap ≥ 0.15 s, keep 0.12 s pad, 0.03 s fade; undo if ASR then loses the last word.
- Each line: gentle compression `acompressor=threshold=0.18:ratio=2.0:attack=12:release=160:knee=4:makeup=1:link=average`, then −20 LUFS (EBU R128), limiter −1 dBFS. Cues matching shout/yell/scream keep a +3 LU lift. Chapter: −20 LUFS, limiter −1 dBFS, MP3 96 kbps mono.
- Pauses: 0.25 s line↔tag in one paragraph (0.4 s if the tag is a full sentence), 0.35 s between chunks of a split paragraph, 0.75 s between paragraphs, 1.6 s after the title, 2.2 s at scene breaks, 0.6 s lead-in, 2.5 s tail.
- Effects are applied after the take is chosen and the line is re-normalized after the effect.

## Telepathy effect "s60" (ffmpeg filter_complex)
Dry band + short comb "resonance" layer + light hall, 60 % of the way from a light to a strong version:
```
[0:a]apad=pad_dur=0.46,asplit=2[a][b];[a]highpass=f=120,lowpass=f=7500[d];[b]aecho=0.9:0.9:7|11:0.56|0.46,highpass=f=300,lowpass=f=4000,volume=0.48[c];[d][c]amix=inputs=2:normalize=0,equalizer=f=3000:t=q:w=1:g=2,aecho=0.87:0.77:76|152|248|380:0.24|0.172|0.11|0.048,alimiter=limit=0.95
```
Loudspeaker/announcer (example starting point; compare dry and processed samples): highpass 320 Hz, lowpass 3400 Hz, +5 dB at 1600 Hz, short echoes 45/90 ms.

## Project layout template
```
<project>/
  README_FOR_AGENTS.md     rules, layout, how to render a chapter
  PROJECT_STATE.md/.json   generated: goal, preferences, cast table, pronunciations, progress, open fixes, decision log
  CHAPTER_STATUS.md/.json  claims and status (edit only through the status tool)
  PROVISIONAL_VOICES.md    temporary voices awaiting review
  FOLLOWUPS.md             non-urgent ideas
  source/                  the ebook
  text/                    chNNN.txt + chapters.json
  script/                  chNNN.jsonl, overrides.json, review_queue.tsv
  cast/                    characters.json, pronunciation.json, respell.json, voices/ (+ provisional/), _history/
  samples/                 auditions, roll calls, effect tests, each with context and choice notes
  production/              preflight/stale-audit and render tools; voices.json, speakers.json, settings.json
    moods/                 per-chapter mood maps
    jobs/<job>/            immutable config, logs, status, metrics, and QA
      chapters/chNNN/      retained segments and assembled chapter master together
        segments/          accepted processed audio, keyed by stable segment ID
        candidates/        optional short-retention alternatives
        chapter.mp3        or the listener-approved chapter format/title
      book.m4b             optional packaged audiobook with chapter markers and metadata
  dashboard_notes.json     listener's rework tags/notes (read before starting)
```

Keep this as one canonical project tree. The chapter master and accepted segments needed to patch it belong in the same `production/jobs/<job>/chapters/chNNN/` folder; do not publish chapter masters to a separate output tree while leaving their retained segments in a separate working root. Temporary candidates can stay on scratch storage while rendering, but copy retained project assets together before closing the job. A listening-copy sync is a delivery mirror only.

## Script segment record (chNNN.jsonl)
`seg, type (title|narration|dialogue|telepathy|effect|scene_break), speaker, text, delivery?, confidence, key (p<para>.<piece>), tts? (text to synthesize when different), fx?, variant?, method, candidates? (if low confidence)`

## Voice entry (voices.json)
```json
{"engine": "<render-engine>", "ref": "<reference.wav>", "ref_text": "<exact transcript of the reference>",
 "template": "Warm, confident man's voice. Delivery: {cue}.",
 "default_cue": "easy and confident, big-brother charm", "fx": null,
 "status": "locked | temporary", "review": "pending | keep | redo | recast"}
```

## Narrator mood file (moods/chNNN.json)
```json
{"moods": [[1, "calm, clear, steady storytelling"], [120, "quick and a little anxious, with dry humour"]]}
```
Each pair = first segment where the mood applies.

## Chapter status file (CHAPTER_STATUS.json)
```json
{"statuses": ["not_started","claimed","building_jobs","rendering","rendered_needs_review","rerender_pending","approved","blocked"],
 "chapters": {"ch003": {"title": "...", "status": "rendered_needs_review", "owner": "agent-name",
   "date": "<date>", "notes": ["OPEN FIX: 19:24 narrator garbled", "temporary voices used: ..."]}},
 "updated": "<iso timestamp>"}
```
Rules: writes take a lock file; `claim` fails if another owner holds the chapter (force only with the listener's OK); only the listener sets `approved`.

## Casting gate (current convention)
- Review every chapter's speaking roster against whole-book attributed dialogue/telepathy counts before each render and rerender. One segment is one line.
- Recurring characters: review the cast for each upcoming render batch and obtain approval for any new or changed voice before rendering, regardless of line count. Preserve already approved voices unless asked to revisit them.
- One-off minor characters: the agent may choose a distinct temporary voice, document it, and call it out without blocking for approval. Use individual playable audio files for auditions, never a combined audition track.
- One-off minor speakers / distinct walk-ons may use stable temporary voices without approval; identify them in the report. A reused generic label does not prove the same person recurs. Fix unclear identity and `unknown` attribution before building.

## Project operating conventions (configure per book)
- Use one configured canonical project workspace. Read the project's agent instructions, current state, chapter status, and listener notes before working; do not duplicate mutable cast or chapter status into this reference.
- Keep selected rendering engines, their approved references, and settings in project records. Compare audition options using identical text, and save the exact approved sample as the reference.
- Create a narrator mood map for every chapter and rerender. Read the chapter and store cues at scene or emotional-tone changes.
- Before building, read chapter notes, run the project's preflight checks, and review attribution. Use the configured launch and status tools. After cast changes, check which published chapters are stale before rerendering. Do not take another worker's claim without explicit direction.
- Run long rendering work detached and resumably in an environment appropriate to the machine. Keep temporary takes under a configured working root; publish masters and QA under the project output root. Avoid fragile multi-layer shell quoting by putting complex commands in scripts.
- A local dashboard can report progress and completion. Keep updates in place so the listener retains their current view. Show completed segments out of total segments and the percentage. Store rework notes in project records and read them before the next run. Use deterministic counters rather than repeated manual status checks.
- Transfer finished chapter audio to the listener's configured destination when requested. Tag or copy without re-encoding when possible. Delivery is not approval; keep transfer failures from affecting the master.
- Report each chapter as an individual audio file with duration and concise QA flags. Call out temporary voices and pending effect or casting decisions. Do not combine files when individual files were requested.
- Use deterministic scripts for counts, preflight, builds, QA, status, notifications, and transfers. Reserve human or agent judgment for attribution ambiguity, voice descriptions, mood changes, QA triage, and listener feedback. Never render through unresolved approval, identity, or effect blockers.

## Master and listening-copy metadata (configure per format and destination)
- Encode format-appropriate metadata into each published chapter master, including chapter title, book/album title, author/artist, track number and total, and audiobook genre; add cover art if desired. Verify tags on the encoded master. For an m4b, also set book-level metadata and chapter titles.
- If a listening copy is requested, copy the tagged master without re-encoding when possible, use a predictable filename, verify the result, and write files atomically where possible. On failure, record a transfer error without damaging the master.
- A delivered chapter remains pending approval until the listener reviews it.
- Optional navigation metadata such as parts or arcs should follow the chosen playback software's capabilities. Preserve global chapter numbering unless the listener requests another structure.

## Monitoring
- A detached watcher can update a local dashboard at a configured interval and issue a desktop notification on completion or failure. Keep live status refresh in-page rather than reloading the document. No periodic agent heartbeats unless the listener asks.
- Progress counts a script segment as done when all its audio units passed their checks; display `segments done / total segments` and the percentage. Job totals must aggregate all chapters in the job, not show one shared chapter-local count as if it were a separate total for each chapter.
- If a listener reports warbling/garbling, use the timestamp and metrics to locate the affected unit. Retake only that unit with its next manual-attempt seed; if it persists, split at a natural sentence boundary and compare. The symptom may occur in several phrases and should not be assumed to be caused by the word at the timestamp. Record observed behavior and workaround separately from any unverified root-cause theory.
