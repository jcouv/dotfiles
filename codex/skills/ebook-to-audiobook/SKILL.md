---
name: ebook-to-audiobook
description: "Use when turning an ebook into a multi-voice audiobook with text-to-speech engines: one narrator plus a distinct voice per character, rendered chapter by chapter."
---

# Ebook to multi-voice audiobook (local TTS)

This workflow draws on production experience with long-form audiobooks. Adapt its thresholds, tools, and settings to the book, hardware, and listener preferences.

Choose engines by capability rather than brand: a voice-design option that can create references from descriptions, and a rendering option that can clone a short reference with per-line style control. Compare suitable current options before committing to a new setup. For an established project, honor its selected engine and saved voice references; repeat comparisons only when requested or when a concrete quality issue justifies it.

For each book, use the workspace configured for that project. Before acting, read its agent instructions, current state, chapter status, and listener notes if present. Those project records, not this skill, are the source of truth for mutable decisions and progress.

Commands are deliberately kept high level. Each stage below can be implemented as a small pipeline script; adapt the names and tools to the project. See `REFERENCE.md` for configurable thresholds, resource and capacity estimates, a suggested file layout, and example status schemas.

---

## 0. Ground rules (do these first)

1. **The listener owns consequential creative choices.** Preserve approved voices unless asked to revisit them. Obtain the listener's approval before rendering a new or changed voice for any recurring character. Review the recurring cast for every upcoming render batch; recurrence, not a line-count threshold, determines whether approval is needed. For a genuinely one-off minor role, choose a distinct temporary voice, document it, and call it out without blocking on approval. Resolve unclear character identity rather than treating repeated generic labels as proof that a role recurs. Obtain approval for creative pronunciation choices and new audible effects or deliveries.
   - Deliver auditions as **individual playable audio files**, one per option. Use the supported audio-embed format with a real absolute path for the current host, then verify that every option appears with a play control before asking the listener to choose. If controls do not appear, repair the audio attachment/embedding method; do not make a separate HTML review page unless the listener asks for one. Never combine cast audition clips.
   - Give each auditioned character a **one-line context summary** with role, age or age impression, personality, and salient relationships. Ground it in the book and cast notes, place it immediately before the audio options, and avoid inventing unsupported details; state uncertainty where needed.
2. **Short samples before long renders.** Audition → roll call → scene check → pilot chapter(s) → full render. Treat a clear user instruction or standing batch authorization as the go-ahead; do not ask again for already-authorized work. Pause only at a real unresolved creative gate or blocker.
3. **Flag the unusual.** Any special effect or unusual delivery (loudspeaker announcer, stutter, telepathy, booming divine voice, chorus, shouting/caps, special markup) is called out in reports **with a small focused side sample** so it can be approved on its own.
4. **Write everything down durably.** Decisions, voice parameters, pronunciations and progress live in files in the project folder (not in chat history). The project will take weeks.
5. **Machine safety.** On someone else's machine, don't touch security settings (antivirus, policy, registry, firewall); stay inside agreed folders. If native installs are blocked, use an approved isolated environment instead of weakening security.

## 1. Sample and select TTS engines

Start with a short, representative passage containing narration and a few character lines. Compare candidate engines by listening and with automatic speech recognition (ASR): transcribe each sample and compare it with the intended text to spot wrong, missing, inserted, or repeated words. Check voice stability across calls, per-line style control, pronunciation, memory fit, and speed. This early sample helps select a rendering engine and, when useful, a separate voice-design engine before casting begins.

**Prefer one rendering engine for the whole cast.** Mixing engines can make voices sound inconsistent next to each other and increases pronunciation-testing work. A single cloning engine for the full cast generally makes voices more consistent; a separate design engine can be used only to create references.

## 2. Clean the text and split it into chapters

- Extract chapters from the EPUB/HTML into one plain-text file per chapter (`ch001.txt` …), plus a `chapters.json` index (title, word count, paragraphs, scene breaks).
- Drop front matter, author notes and afterwords (keep them aside; a blurb can become a spoken intro).
- Normalize: one title line, explicit `[SCENE BREAK]` markers, keep emphasis as light markup (`*italic*`, `**bold**`), keep special markup the book uses for non-speech (e.g. `>concept<`) because it will need a rendering rule later.
- Read the author's notes for guidance about intended voice contrast, character identity, or pronunciation; move relevant findings into the project's cast and pronunciation notes.

## 3. Attribute dialogue, build the cast list and pronunciation sheet

**Attribution** turns each chapter into a script: one record per segment with `type` (title / narration / dialogue / telepathy / effect / scene_break), `speaker`, `text`, an optional `delivery` cue, a `confidence`, and a stable key (paragraph.piece) for overrides.
- Automatic attribution can be useful but is not reliable enough to render blindly. Spot-check it, especially low-confidence lines, descriptor-only speakers, and long runs assigned to one voice.
- Send low-confidence attributions to a **review queue**; calibrate the threshold to the attribution tool and review capacity.
- Hand fixes go into an **overrides file** keyed by the stable segment key, so they survive re-running the attributor.
- **Descriptor-only speakers** such as an unnamed stranger or a member of a group can fall to the last named speaker. Use context to identify them when possible; otherwise apply the project's generic walk-on role or a supported character variant, and leave unresolved cases in the review queue.

**Cast list:** every speaking character with id, aliases, gender, age, physical description, personality, relation to major characters, line/word counts and a tier (main / minor / walk-on group). Use two concise sentences per role to cover age, appearance, personality and relationships. Aim for clearly distinctive voices across the cast. Include accent options in auditions where they fit the setting and character backgrounds, using them to add contrast without caricature. Related characters can share a compatible accent family while remaining distinguishable. Role tier helps plan audition depth; recurrence governs whether approval is required.

**Pronunciation sheet:** record decided pronunciations for invented names and terms, plus unusual, unfamiliar, technical, or potentially ambiguous words. Use context and reliable references to check them; flag uncertain cases and ask the listener to confirm when a pronunciation is unclear or a creative choice is needed. A global default rule ("plain English reading") plus explicit listener exceptions keeps the sheet manageable. Then build a **per-engine respelling table**: what text to send each engine to get the intended pronunciation. Test frequent or easily misread words in a short sample before rendering the chapters where they appear.

## 4. Master the scripts (text-focused, before character auditions)

Finish this text and annotation pass before character voice auditions:

- Finalize chapter text, segment boundaries, stable segment keys, and script overrides. Resolve the attribution review queue and run final misattribution checks: compare speech-tag names with assigned speakers, check pronoun references against assigned speakers, inspect suspicious runs of consecutive segments assigned to one speaker, and resolve every `unknown` or descriptor-only attribution.
### Context-first attribution review

When attribution is unknown or low-confidence, use the source passage and surrounding script context before accepting a candidate or assigning a new role:

- Read the complete source paragraph and nearby paragraphs, then compare the script segments around it. Speech tags can appear after the quoted line, and a quoted paragraph may be split into several segments; use grammar to assign the tag to all pieces of that utterance.
- Track who is present and speaking across turns. Check names in nearby narration, pronouns, actions and reactions, scene transitions, and repeated passages or chapter restarts. Reuse an earlier attribution only when the wording and context match.
- Treat the attributor's candidate list as a clue, not evidence. Verify the choice against the source text; an obvious speaker tag or turn sequence can resolve a low-confidence line even when the model did not rank that speaker first.
- Run the explicit-tag and pronoun-reference consistency pass over every chapter, not only queued rows: high-confidence alternating-speaker guesses can still contradict a tag attached after split dialogue. Apply a tag to every piece of the utterance it governs.
- Map a clone or simulacrum's speech to the underlying character and use the project's established variant convention. For unnamed but distinguishable people, use the existing `walk-on:<kind>` role when the text supports it.
- Do not invent a named identity or unsupported gender for an indistinct “someone,” crowd, or voice. Keep it under the project's generic walk-on/voice label and in the review queue if context cannot resolve it.
- Check whether quotation marks are spoken dialogue or merely emphasis/irony in narration. Correct the segment type with a stable-key override when the source shows it is narration.
- Record corrections in the overrides file, regenerate affected scripts with the project attribution tool, and refresh the review queue so resolved rows do not linger. Back up overrides before edits; mark a chapter verified only after checking the whole chapter.

- Confirm the speaking roster and whole-book line counts. Record cast descriptions, relationships, tiers, and pronunciation decisions in the text-side project records.
- Mark unusual, unfamiliar, technical, or potentially ambiguous words for pronunciation review. Decide straightforward readings from context and reliable references; put genuinely unclear or creative choices in a review list for a short pronunciation sample before production rendering. Maintain per-engine respellings where needed.
- Read each full chapter and finalize its narrator mood map, with delivery cues changing at scene or emotional-tone breaks. Store it alongside the script (for example, `production/moods/chNNN.json`). Ordinary mood-map choices are agent work and do not need listener approval. Avoid constant cue changes; use `[1, "calm, clear, steady storytelling"]` only when the opening is neutral.
- Finalize text-level delivery cues and markup. Mark special effects and unusual audible deliveries in the script, record the intended treatment, and list any side samples or approvals still needed; those samples can be made during voice auditions, before rendering.
- Finish and version the text package before character auditions: record chapter text, segment attribution, overrides, pronunciation notes/respellings, delivery cues, mood maps, and effect/markup instructions. Auditions must use finalized lines and character context. If any text-side input changes later, reopen the affected scripts, repeat the relevant checks, and finalize a new version before rendering.

## 5. Design voices, audition, roll call, lock

**Design then clone.**
1. Write a voice description per character (age, register, timbre, pace, attitude, accent, "clean close-mic recording, smooth").
2. Generate it with the design model using **several seeds** (for example, 3–5). Pick by ASR cleanliness first, then F0 nearest the intended pitch, then ear.
3. **Save the chosen WAV as the voice's reference, with its exact transcript (`ref_text`).** Re-running the design model does *not* reproduce the same voice, even with the same prompt and seed on another machine. From now on, always clone from the saved file.
4. Optional: once you have a good cloned take of the character saying a real book line, you can use that take as the reference (it often fits the cloning engine better).
5. Render with the cloning engine using an instruction template: `"<short voice tag>[, with <accent>]. Delivery: {cue}."`. Example: `"Crisp, precise voice. Delivery: a little cold and quietly sardonic."`. Each voice also gets a **default cue** used when a line has none.

**Auditions are iterative.** Each candidate says:
> "I'm <Name>. I'm <one-sentence description including age, personality, and any important relationships, such as 'I'm X's sister.'>."

Follow this with one or two real lines from the finalized script. Offer 2–3 variants per round, gather the listener's feedback, and adjust the voice description or accent options as needed. Repeat until the voices are suitable and clearly distinct. Mentioning family or other important relationships helps keep related characters' accents compatible.

**Roll call.** Once a full cast exists, render every voice back to back in this order: **narrator first, then men, then women, each group sorted by measured median pitch (F0, low to high) and tonality only** (not by importance or alphabet). This is where "too alike" problems jump out. A full roll call is useful for reviewing the complete cast; make a partial roll call on demand when adjusting a few characters, including relevant relatives or comparison voices as needed.

**Measure similarity.** Compute speaker-embedding similarity between all locked voices. Pairs above ~0.95 are likely to be confused; listen to them side by side and re-design one. Accents are a cheap, effective differentiator (use accent differences where they fit the characters and setting).

**Alternative: design directly in the rendering engine.** Some cloning engines can generate a voice from an instruction alone, without a reference. If supported, generate several options per role, each saying the same introduction and dialogue; list each option's median pitch and nearest existing cast voice by similarity. Then **use the exact approved recording as the reference**. This can avoid a hand-off between engines.

- Uncast minor one-off speakers may receive a temporary voice based on their cast note and first lines; record it in the provisional-voices file and keep it stable wherever that person recurs. If a purported one-off recurs as the same person, return to casting and get the required approval before rendering. Map a recurring role (such as an announcer) to one consistent voice.
- Make the focused side samples identified during script mastering and obtain any required approval for unusual effects or audible deliveries before rendering affected chapters.
- **Lock** each voice in a cast file: reference path, `ref_text`, engine, instruction template, default cue, accent, effects, status (`locked` / `temporary`), audition sample and a decisions log entry. Back up the cast file before every change.

## 6. Render (detached, resumable, best-of-N)

### Per-chapter preflight (for chapters in the upcoming render)

- Claim the chapter in the status file (step 9) so no other agent works on it.
- Confirm the text package is finalized and that its recorded versions of text, attribution, overrides, pronunciation data, delivery cues, mood maps, and effect instructions still match the current project state.
- Verify that voice assignments and required casting, pronunciation, effect, and delivery approvals are complete, and that the render job will use the approved references and settings.
- If text or attribution changed, return to script mastering (step 4). If a voice choice or audio approval is unresolved, return to auditions/casting (step 5). Do not edit script content or decide creative matters during preflight.

### Render pipeline

Pipeline stages per job (one or more chapters). A **take** is a candidate recording for an individual render unit/line, not a full alternate chapter. The normal deliverable is one assembled MP3 per chapter; do not generate chapter-level alternates unless requested.
1. **build** – deterministically compile the finalized script with approved cast assignments and engine respellings into render units (one per dialogue line / narration paragraph; split anything over ~60 words at sentence ends), including text, instruction, voice, and effects. This is a conversion step, not an opportunity to revise the script.
2. **design** – create any missing temporary references.
3. **gen (round r)** – one take per unit that hasn't passed yet, with a **deterministic seed per unit and round**. Derive the seed from a hash of the unit's *content* (unit id, speaker, voice, text sent to TTS, instruction, reference file and reference transcript), then add the round number, plus a separate offset for each manual retake. Position-based seeds such as `round × 100000 + unit position` change when a job holds different chapters or lines move, so prefer content-based seeds. Content-hash seeds give the same take for the same line in any job, a new seed automatically whenever the text, cue or voice changes, and a guaranteed new variant on each manual retake instead of a repeat of the take you rejected.
4. **check (round r)** – trim lead/tail, transcribe with ASR, count name-tolerant word errors, sanity-check duration vs. word count, and run name/phoneme checks on tricky names. Passing takes are done; failing takes get another round, up to 5 rounds (more for notoriously hard names). ASR is a screening signal, not proof that a take is bad: names, contractions, hesitation, and short fragments can be misrecognized. Listen to persistent failures and decide whether to retake or accept them based on the audio.
5. **assemble** – choose the best passing take per unit, apply effects and per-line loudness normalization, add pauses, normalize the chapter, and encode. Save the selected, fully processed audio for each unit separately under durable job storage, keyed by its stable segment ID, along with its render config and timing metrics. Keep these accepted segment files after chapter assembly so a later patch can reuse every unaffected segment.
6. **qa** – F0 and speaker similarity of every chosen take against its voice; write a `qa.md` of flagged lines.

**Run it as a detached background job**, never inside an interactive tool call or ssh session that can time out. Each take is written atomically and existing takes are skipped, so after a crash relaunch the same job; a lock prevents duplicate runs. Prefer one persistent local dashboard, driven by a deterministic watcher, plus desktop notifications over agent heartbeat polling. Before launching a long background job, arrange a completion notification that will reach the listener and agent; completion notification is required. Prefer progress written by the job itself to a compact dashboard or event log, with concise updates at meaningful milestones. Use a tokenless dashboard or notification watcher for progress rather than keeping the agent turn alive to poll; poll only when the listener explicitly asks. Do not assume the agent will wake without a completion event. The dashboard should update progress in place without a full-page reload, so the listener keeps their tab, scroll position and notes. Show progress as completed **segments / total segments** and a percentage; a segment counts done only when all of its audio units pass checks. Use the label “Segments,” not “Takes.” Save an immutable job config beside the output. A timed-out monitoring session does not imply that the render process stopped; check its marker and status before restarting.

**Durable project layout:** Keep all assets needed for future retouching under one canonical book project folder: source ebook, extracted text and chapter index, scripts and overrides, cast and pronunciation data, voice references, audition samples, job configs/logs/metrics, retained accepted segments, assembled chapter masters, and the packaged audiobook. Store each chapter’s retained segments beside that chapter’s assembled master in the same chapter folder; do not keep retained segments in a separate canonical tree or working root. Temporary candidates may use fast scratch storage during rendering, but place accepted segments and job records into the canonical project before marking the job complete, then verify them. Keep the packaged book in that same project tree. A listener’s synced listening copy can be a separate delivery mirror, not the only copy.

## 7. Listen, give timestamped feedback, retake

- Render a **pilot of 1–2 chapters** first and have the listener go through it end to end.
- Feedback is collected as **chapter + timestamp + note** (e.g. "ch03 19:24 narrator garbled for a few seconds"). Record it immediately in the chapter's status notes as an open fix.
- Map a timestamp back to its unit with the assembly metrics (each unit's start time). Reset only the affected units, moving superseded takes aside without deleting them; reuse the retained accepted audio for every unaffected unit. Relaunch so only reset units re-render, then reassemble the chapter from the retained and replacement segments.
- **QA flag triage:** most flags are noise. Very short speech tags score low on speaker similarity because embeddings are unreliable under ~1.5 s, so don't chase them. Do listen to: lines that never passed the ASR check, name-check failures, big F0 deviations on longer lines, and every effect.
- Batch pilot fixes and listener-reported issues into one retake pass.
- **Expect a lot of flags.** A render batch may produce many QA flags. The worst similarity scores are often tiny interjections ("Uh-huh,", "Err, no,"). Triage by flag type, not by count.
- **Listening copy:** sync each finished chapter as soon as it is ready, without waiting for the rest of its batch or for listening approval. Use the listener's chosen destination and preserve individual chapter files; copy or transfer without re-encoding when possible, and keep the project master. **Delivery is not approval**; the listener can report problems for later fixes. Record transfer failures without damaging the master.
- **When the cast changes, audit for stale masters.** Voice swaps, recasts, and accent changes can make published chapters stale. Record for each decision whether existing masters stay as they are or get re-rendered. A "stale" check compares each published master's saved config with the current voices, attribution and respellings, so the listener can decide what to re-render.

## 8. Assemble the book

- Before assembling, agree with the listener on the deliverable format and codec/container (for example, individual MP3 chapters, AAC audio in an M4B, or both), and whether to preserve separate chapter files. Confirm that player-facing chapter titles are informative and come from the finalized chapter index, not generic labels. An embedded cover image is optional; if wanted, preview options and get the listener's choice before embedding it.
- Per line: gentle compression to smooth unintended sentence-to-sentence level swings, then -20 LUFS. Preserve intentional expressive dynamics; lines whose cue says shout/yell/scream keep a +3 LU lift. Loudness normalization alone does not control short-term dynamics, and overly strong compression can flatten performance.
- Per chapter: loudness-normalized master (example: -20 LUFS, -1 dBFS limiter, 96 kbps mono MP3). Encode format-appropriate metadata into each master before publishing: chapter title, book/album title, author/artist, track number and total, and audiobook genre; include cover art if desired. Verify the tags on the encoded master.
- Book: when requested, package the chapter masters into one **M4B with named chapter markers**, using the proper chapter titles from the finalized index rather than generic labels. Preserve the individual chapter masters and place the book file in the listener's chosen final destination. Prefer stream copy so packaging does not re-encode the audio; prepare chapters, book metadata, and approved cover art in one pass when practical. Preview cover options and get the listener's choice before embedding or editing artwork. Before replacing an existing book file, verify its audio codec, chapter count and names, book metadata, and embedded cover.

## 9. Multi-agent coordination

- One canonical project folder; any other copy is a mirror, and the canonical one wins on conflict.
- A README for agents (rules, layout, step-by-step, and a follow-ups file for the listener's later ideas), a generated `PROJECT_STATE` (decision log, cast table, open fixes, next steps) and a `CHAPTER_STATUS` file edited only through a small tool that takes a lock and **refuses to claim a chapter someone else owns**.
- Statuses: not_started, claimed, building_jobs, rendering, rendered_needs_review, rerender_pending, approved, blocked. Only the listener sets `approved`.
- Maintain one local status dashboard for the listener and agents; do not create a separate per-render progress card. Keep it compact, with three areas: Current Work (active render and queue, with a live segment progress bar), Chapters (complete list, all/done/undone filter, rendered chapters treated as done), and Cast. Chapter and role status controls double as the rework toggle; show a wide notes box only while rework is selected. The cast list is sorted by whole-book line count and filterable by chapter and cast status. Role descriptions are two sentences covering age, physical traits, personality and relation to major characters; give siblings compatible accent families. Preserve page position by updating the dashboard in place, not by automatically reloading it. The listener's rework notes live in `dashboard_notes.json`; read them before work and preserve them when updating generated dashboard data.
- Each agent uses its own job names and never resets someone else's job. When stopping, release or advance the status and leave a note.
- Reports to the listener stay compact: file paths, duration and loudness, QA flags, temporary voices used, effects awaiting approval, decisions needed.

---

## Pitfalls and lessons learned

- **Respelling variance.** A frequently used invented name may be mispronounced, especially at the start of a line. Test simple respellings in the selected engine and add an automatic phoneme check (phoneme recognizer → IPA pattern) that catches the intended pronunciation and triggers retakes when needed. Prefer the simplest respelling plus automatic checking over clever audio surgery.
- **Respellings are per engine.** Different engines may need different respellings for the same name. Keep a per-engine column and test each frequent name in the engine you actually render with.
- **Mixing engines** made voices inconsistent; moving the whole cast to one engine fixed it.
- **Voices too alike.** Two young women ended up too close (similarity 0.98); a teen girl was too close to a child. Check pairwise similarity and the roll call; accents and age shifts help.
- **"Too loud" is often delivery, not level.** Fix it in the cue ("conversational, not loud"), not the mixer.
- **ASR is a screening signal, not a verdict.** Use it to flag possible omissions or pronunciation problems, but listen to the actual segment before rejecting a take; ASR can also mishear names, contractions, and short fragments. A clean transcript does not rule out warbling or other audible defects.
- **Tail artifacts.** The cloning engine sometimes adds a short burst after the last word; trim it with a gap-then-burst detector, and undo the trim if ASR then loses the last word.
- **Telepathy and other effects are per utterance.** Mark whether each line is spoken, telepathic, or otherwise processed in the finalized script; do not apply an effect to every line from a character or across a whole scene. Compare effect strengths on the same dry take so only the effect changes, and check intelligibility after processing. Spoken lines stay dry.
- **Special markup** (`>concept<`, `**booming**`, asterisk emphasis, ALL CAPS) is silently stripped unless you define a rule (a set-off pause, a "booming" DSP chain, a stress cue). Decide each one with a side sample, and don't assume the "obvious" treatment: test alternatives with a side sample because listener preference may differ from the assumed treatment.
- **Effects: show dry and processed side by side.** Compare dry and processed samples side by side. Approve the effect and the voice separately.
- **Accents are taste and can be reversed.** An accent may later be retired and the character recast without one. Keep the old references and samples so you can go back.
- **Shell quoting across OS layers.** Shells and runtime environments can mangle inline quotes. Put commands in script files and call those.
- **Descriptor-only speakers** fall to the wrong character; add attribution rules and recheck the chapters where they occur.
- **Misattribution checks during script mastering** are far cheaper than retakes after listening.
- **Design isn't reproducible** — save references, never re-design a locked voice.
- **Long blocking calls** to watch a render get cut and look like crashes; detach and use the local dashboard/notifications. Reserve model tokens for casting, ambiguous attribution, mood decisions, and interpreting meaningful QA/listener feedback; status collection, counters, file checks and transfers are deterministic tasks for scripts.
- **Warbling or garbling can be intermittent and may escape ASR.** Use the listener's timestamp to find the exact render unit, inspect its text/voice/instruction and saved seed, then retake with a fresh manual-attempt seed. Compare and retain the old and new segment samples with enough context to identify the line, voice, settings, and engine version; this creates a useful regression set. Splitting at a natural sentence boundary may help localize or work around a failure, but does not prove the word caused it. Do not claim a root cause without evidence; record observed symptoms separately from hypotheses.
- **Small disks fill up** with takes; keep working files on the big disk.
- **Unexplained glitches** (a few seconds of garbled narrator in an otherwise clean chapter) can happen even after ASR passes; timestamped listening is still required. Treat a successful retry as a workaround, not proof of a root cause.

## Decision checklist for the listener

- [ ] Engine choice (after the shootout).
- [ ] Narrator voice and narration style.
- [ ] Each main character's voice (audition pick), accent, default delivery.
- [ ] Roll call approved as a whole.
- [ ] Pronunciation rule + exceptions; spellings for frequent invented names.
- [ ] Rendering rules for each effect and special markup (telepathy strength, announcer, booming, stutters, concepts, emphasis).
- [ ] Casting policy: review and approve new or changed recurring voices; call out temporary voices for one-off minor roles without blocking.
- [ ] When a voice changes: re-render existing chapters or leave them?
- [ ] Where the listener wants chapter audio delivered (for example, a device or synced folder).
- [ ] Pilot chapters approved → go for batch rendering.
- [ ] Per chapter: approve, or list timestamped fixes.
- [ ] Final assembly format (m4b, bitrate, cover).
