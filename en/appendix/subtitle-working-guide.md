# Subtitle Working Guide | Multimodal Recognition, Translation QA, and Delivery Review

> **Scope:** This is a redacted tutorial for synthetic short clips and independent-copy workflows. It does not process real source text, subtitles, audio, video, manuscripts, audience information, or cinema data. `FACT-LOCAL` means an approved redacted method record; `PROPOSAL` means a reusable recommendation; `SIMULATED` means a synthetic exercise; `NOT-TESTED` means not performed in this run; `SOURCE-PENDING` means awaiting confirmation. Record “what was heard” separately from “what was seen,” then make the combined judgment.
>
> See the [DCP chapter](../05-dcp.md) for the related DCP-copy workflow.

## 1. What “multimodal” means

Multimodal work is not “send one audio track to recognition, then translate each line.” It joins **sound, picture, context, and background** to judge whether the same subtitle is correct:

- **Sound:** dialogue, accents, overlapping speech, laughter, music, lyrics, ambient sound, and speaker position;
- **Picture:** mouth movement, actions, cuts, picture cards, manuscripts, clippings, slogans, screen text, and overlays;
- **Context:** preceding and following turns, references, narrative time, tone, repeated counts, numbers, and omissions;
- **Background:** names, places, terminology, historical or cultural clues, genre, and the reading order needed by the audience.

`FACT-LOCAL`: The approved method record requires cross-checking English dialogue, a Spanish transcription candidate, a script, and the picture; after formal dialogue is obtained, segment by the original language and align the other language by time, not by line number. This is a redacted method record and does not prove that any real project received a full human listening pass.

## 2. Full workflow: two multimodal passes, then human closure

### 2.1 Build an input inventory

Use the following placeholder objects for a synthetic exercise:

- `SYNTHETIC_AUDIO_TRACK`: synthetic dialogue, music, and ambient sound;
- `SYNTHETIC_PICTURE`: synthetic shots containing ordinary scenes, a slogan, manuscript/poetry lines, a clipping, lyrics, brief screen text, and an overlay;
- `SYNTHETIC_CONTEXT_NOTE`: meaningless background notes for roles, scenes, and terms;
- `SYNTHETIC_SUBTITLE_V1`: preliminary transcription or existing subtitle;
- `SYNTHETIC_TERMS`: terms, names, and special-glyph list requiring confirmation.

Record the source, version, acquisition method, whether the text is human-written, and whether it is an OCR/ASR result. A sentence without a source is `SOURCE-PENDING`; do not turn a guess into final copy.

### 2.2 Stage one: convert the audio track to text

1. Lock the track version, language, channels, and start/end range.
2. Convert the track to candidate text while retaining segmentation, timing, and uncertainty markers.
3. Do not call automatic recognition a final transcript. Unclear speech, overlap, lyrics, and background masking go into an issue list.
4. Build indexes for speakers, shots, and picture text at the same time so that each candidate can be returned to the video.

At minimum, output: `line_id`, candidate text, start/end time, speaker or unknown, confidence state, and issue note. `PROPOSAL`: store time in one consistent format; do not change time just because wording changes. If time must change, record why and where it was rechecked.

### 2.3 Stage two: multimodal recognition review

Review audio, picture, context, and background together for every line, not just the text:

- replay line onset, line ending, swallowed sounds, overlaps, and ambient masking;
- check mouth movement, speaker position, and cuts to identify who is speaking;
- read picture titles, handwriting, slogans, and screen information that may change the meaning;
- read preceding and following turns to check pronouns, numbers, repeated counts, and tone;
- check the terminology list, names, and background; retain two candidates when the choice is unresolved and locate the disagreement.

**Disagreement format:** `line_id + time range + modality + candidate A/B + current reason + reviewer needed`. A synthetic record may say “`L-004 / 00:00:12.10–00:00:13.02 / audio unclear, picture shows two speakers / A or B / context favours B / human review`”; it must not put real dialogue into the public guide.

### 2.4 Stage three: a second multimodal review during translation

Translation is not a text-only handoff. Revisit every translated segment:

- Does the translation match the tone, pause, politeness, and relationship heard in the audio?
- Do a slogan, manuscript, lyric, or screen text require the subtitle to avoid, echo, or separately display the picture text?
- Is the translated length compatible with reading time, cuts, and overlay position?
- Are terms, names, numbers, repetitions, and keywords consistent?
- Is background being used only to clarify meaning, without turning an inference into a picture fact?
- Are special glyphs, dashes, strikethroughs, line breaks, and poetry structure preserving their function?

The translation review must be able to return to the candidate text, picture node, and context. “It reads smoothly” is not the only test. If a double meaning cannot be resolved, retain the disagreement and send it to a human decision.

### 2.5 Stage four: human review and disagreement closure

Use at least two human passes:

- **Text pass:** check omissions, repetitions, spelling, terms, numbers, punctuation, names, and special glyphs line by line;
- **Audiovisual pass:** play from start to finish, focusing on issues, cuts, overlays, brief flashes, songs, and the tail;
- **Closure:** every disagreement gets a decision maker, reason, processed version, and recheck result; an undecided item cannot be marked complete.

`NOT-TESTED`: No real subtitle or real film received a full human listening pass in this run. This section is a reusable method and synthetic coverage, not a pass certificate for any real title.

## 3. Picture-text cases

### 3.1 Slogans, signs, and posters

First decide whether the picture text is narratively necessary, duplicates dialogue, or needs its own subtitle. Record appearance/disappearance, position, and reading order. When a subtitle overlaps a picture card, preserve readability of both layers; if they need different positions, record whether the item is picture text, a separate subtitle, or a translation note.

### 3.2 Manuscripts, poetry, and damaged pages

Record the original lineation, spaces, dashes, strikethroughs, and breaks. Do not turn poetry into ordinary prose. Confirm shot order before confirming the display time of each page or line. Mark damaged text as unreadable or pending; do not complete it from context.

### 3.3 Clippings, book pages, and multi-column text

Separate columns before reading order. Distinguish heading, body, note, date, and byline. Image recognition is only a first pass; return to the picture, especially for low resolution, skew, glare, and occlusion. Retain position and status for unreadable characters instead of inventing them.

### 3.4 Lyrics and music masking

Lyrics are governed simultaneously by sound, melody, repetition, singer, and picture. Do not mechanically deduplicate repeated lyrics; decide each occurrence from the song structure and image. Preserve candidates for unclear portions and replay a cleaner passage or channel before deciding. When lyrics overlap dialogue, record layer, position, and reading priority.

### 3.5 Brief screen flashes

Review short screen text frame by frame or shot by shot. Record appearance/disappearance, cuts, font, and whether dialogue occurs at the same time. If the flash is too short, do not create an unreadably long subtitle just to include every character; record the readability issue for a human decision and locate it on the timeline.

### 3.6 Overlays and double-layer readability

Dialogue subtitles, picture cards, lyrics, and notes may appear together. List the source and priority of each layer, then decide position, line breaks, style, or whether a repeated layer should be omitted. Check a still frame to ensure both layers are readable; a subtitle editor's text list is insufficient.

### 3.7 Special glyphs

Preserve the function of the original form: strikethrough, handwriting, superscript/subscript, non-Latin letters, diacritics, variant characters, vertical writing, unusual capitalization, poetry spacing, and punctuation. If a font lacks a character or rendering drops a glyph, record a glyph issue instead of silently replacing it with an ordinary character. Recheck the exported result in the target player or renderer.

## 4. Timing and layout

1. Establish start/end points from speech and picture events before line breaking and translation compression.
2. Check whether a line starts with the mouth/sound and whether its ending is covered by the next line, cut, or picture text.
3. Do not use source line numbers as a substitute for timing; language segmentation may differ.
4. Create separate events for slogans, manuscripts, clippings, and flashes according to picture appearance.
5. Break long sentences without losing meaning or speaker identity; do not turn a question-and-answer exchange into unreadable fragments.
6. Replay head, middle, tail, and special-style checkpoints; if the tail contains subtitles, do not inspect only ordinary dialogue.
7. Before output, confirm encoding, line endings, styles, and language markers against the delivery path.

`PROPOSAL`: Use four separate review columns: “text correct,” “time correct,” “picture readable,” and “style preserved.” Only after all four are complete should the work enter MKV or DCP packaging. An incomplete column is `NOT-TESTED` or `SOURCE-PENDING`; structural verification cannot replace it.

## 5. Sidecar, separate-track, and rendered-picture versions

- **Sidecar review:** play the subtitle together with the synthetic source first and complete audiovisual review and the coverage matrix.
- **Separate subtitle track:** when a tool such as `mkvmerge` stores a switchable track, record track language, order, and player readback; this does not prove that a cinema DCP will support that track.
- **Rendered picture:** if subtitles must be rendered into the picture, record the rendering tool and version; once burned in, do not add the same-language track again.
- The official entry points are [FFmpeg](https://ffmpeg.org/), [MKVToolNix](https://mkvtoolnix.download/), and [libass](https://github.com/libass/libass). No real media, paid service, or cinema device was processed with them in this run, so hands-on execution is `NOT-TESTED`.
- Before entering DCP-o-matic, confirm that the subtitles are either already in the picture or carried as a separate track; do not allow both to exist without a deliberate decision.

## 6. Minimum coverage matrix

| Case | Sound | Picture | Context/background | Timing | Glyph/style | Human review |
|---|---|---|---|---|---|---|
| Ordinary dialogue | replay, speaker | mouth, cut | turn, terms | start/end, overlap | punctuation, breaks | line + full play |
| Slogan/poster | whether dialogue mentions it | position, order | narrative function | appear/disappear | case, font | still-frame review |
| Manuscript/poetry | narration or ambient sound | line order, damage | poetic form, background | each line | spaces, strikethrough | human final |
| Clipping/book page | relation to speech | columns, heading | date, byline | shot nodes | notes, diacritics | OCR then picture |
| Lyrics | singing, melody, repetition | performance | song structure | section/repetition | breaks, punctuation | replay review |
| Brief screen flash | simultaneous speech | frame/flash | priority | short event | special glyphs | slow-motion check |
| Overlay | multiple sources | multiple positions | layer and avoidance | same interval | style distinction | still + full play |

## 7. Disagreement log and rework

Retain at least: `line_id`, version, time range, problem modality, candidates, picture/sound/context evidence, decision, reviewer, and review date. Common failures and rework are:

| Symptom | First check | Rework | Success signal |
|---|---|---|---|
| ASR omits a line | overlap, music, channel | replay, add candidate, mark issue | candidate is replayable and assigned |
| Translation is semantically right but tonally wrong | turn, relationship, background | revisit modalities, revise, review | tone, terms, and picture agree |
| Picture card is omitted | shot, OCR first pass | create picture-text event, read manually | appearance and content recorded |
| Lyrics are mechanically deduplicated | repetition and melody | decide each occurrence by structure | each repetition has a reason |
| Two layers cover one another | still frame, subtitle region | change layer/position or split tracks | both layers readable |
| Subtitle disappears mid-way | timing, cut, output track | fix endpoints and repackage | head/middle/tail readable |
| Strikethrough or glyph lost | export and player rendering | change font/style, replay | function preserved |

A structure check, player check, or DCP integrity check only covers its own layer; none replaces human multimodal review.

## 8. Handoff into DCP delivery

Only hand a “reviewed subtitle version” into the DCP process with its version name, language, sidecar/separate-track/rendered-picture form, coverage matrix, unresolved disagreements, and reviewed checkpoints. After DCP creation, sample head, middle, tail, dark scenes, bright scenes, picture cards, and special tail styles. After changing subtitles, picture, or venue, remake, play in Player, run complete verification, and recheck under the cinema's formal settings.

This guide does not turn one subtitle-group experience, one parameter, or one filesystem into a universal cinema acceptance rule. It does not present a CLI, synthetic clip, or text-structure check as GUI work, field work, or full-film listening review.

## Sources and status

- `FACT-LOCAL`: approved redacted subtitle-method summary, retaining only method-level information and no original lines, source files, internal timecodes, or real records;
- `FACT-OFFICIAL`: official [FFmpeg](https://ffmpeg.org/), [MKVToolNix](https://mkvtoolnix.download/), and [libass](https://github.com/libass/libass) entry points plus official DCP/cinema-delivery material;
- `SIMULATED`: synthetic cases, placeholders, and coverage matrix;
- `NOT-TESTED`: no real subtitle, real source, paid cloud recognition, cinema field work, full human listening pass, or packaging run was performed in this run.
