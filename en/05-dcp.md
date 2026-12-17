# 05 | DCP, Cinema Delivery, and Acceptance Playback

> **Scope labels:** This chapter is a redacted tutorial for independent copies and a synthetic short-clip exercise. `FACT-OFFICIAL` means a public official source; `FACT-LOCAL` means approved local redacted GUI/CLI evidence from this run; `PROPOSAL` means a Flower Moon working recommendation; `SIMULATED` / `CLI-EVIDENCE` means a synthetic exercise; `NOT-TESTED` means not performed in this run; `SOURCE-PENDING` means it still requires confirmation. No one-off parameter is a universal cinema preset.

## 1. Ask the cinema first

Put the cinema's answers into a delivery questionnaire before creating the DCP project. Confirm at least:

- which server or Theatre Management System (TMS) will receive and ingest the copy, and who will perform the ingest;
- which DCP standard, container aspect ratio, resolution, frame rate, audio-channel layout, and language version are accepted;
- whether the item is a test, short, trailer, or feature, and how the head, tail, and Composition Playlist (CPL) are to be identified;
- whether the cinema accepts a separate subtitle track or only a picture in which subtitles are already rendered;
- the delivery drive interface, partition and filesystem, and the latest ingest time;
- whether the cinema can test-play it with the formal show settings and how it will confirm delivery close-out, ingest, and test-playback results.

`PROPOSAL`: For venue discussions, prioritize cinemas on a metro line or at an interchange of several metro lines, while also checking nearby roads, mall parking, and loading convenience. This is a venue-communication recommendation, not a technical acceptance requirement.

Before the cinema confirms these items, do not treat `exFAT`, one aspect ratio, one bitrate, or one channel count as a default. The ISDCF delivery recommendation is a voluntary public recommendation, and its filesystem advice cannot replace confirmation from the target cinema server.

## 2. Build an independent project from a synthetic short clip

This exercise uses only synthetic inputs without a real title, person, dialogue, or business record: `SYNTHETIC_PRACTICE_CLIP`. Do not copy a real source, subtitle, cinema name, or internal filename into the exercise.

### 2.1 Create a new project

1. **Input:** the synthetic clip, synthetic audio, and the cinema questionnaire.
2. **Click:** In the DCP-o-matic main program, choose `File > New...`.
3. **Judge the settings:** In the new-project dialog, enter a synthetic project name and a working directory with enough free space. The official manual calls a “film” the collection of content and settings to be made into a DCP, stored in a disk folder. `FACT-OFFICIAL`.
4. **Look for:** a new project window whose name and working directory match the input.
5. **Success signal:** the project can be saved; its content area is empty or ready for content; no content from another project has carried over.
6. **Rework:** close without overwriting another project and create a separate directory through `File > New...`; do not experiment in an existing production project.

`FACT-LOCAL`: The main program in this run was **2.18.53**. `File > New...` and the save controls appeared in native GUI accessibility readback. The public manual pages do not display the same local build number, so the version fact and the menu fact are kept separate.

### 2.2 Add files and inspect the content first

1. **Input:** select only the synthetic video or synthetic MKV; record whether a subtitle track is present.
2. **Click:** In the project window choose `Content > Add file(s)...`, select the file in the chooser, and confirm.
3. **Judge the setting:** wait for content analysis to finish; do not infer aspect ratio, frame rate, or channels before analysis completes.
4. **Look/listen:** use the slider below the preview to visit the head, middle, and tail; `Play` may be used as well. Check for black frames, flashes, edge cropping, aspect-ratio changes, and readable text; listen for missing sound, clipping, or left-right displacement. A synthetic exercise is not a real-source acceptance test.
5. **Success signal:** the content item appears, the preview can be located, analysis has finished, and duration and frame rate can be read back.
6. **Rework:** if the item does not appear, analysis stalls, or the preview is abnormal, remove the item and inspect the synthetic input with an independent tool before adding it again; do not tune DCP settings to hide an input problem.

`FACT-OFFICIAL`: Chapter 3 of the official manual uses `Add file(s)...`; after analysis, the preview slider and `Play` can be used to inspect content. `FACT-LOCAL`: this run's GUI readback contained `Content > Add file(s)...`, content duration, preview, and playback controls.

### 2.3 Scaling and colour

On the content's `Video` page, read back each of the following:

- `Scale`: confirm how the source is placed in the DCP container; preserve the aspect ratio unless a deliberate decision says otherwise;
- `Source colourspace` and range: use the source record, not the appearance on one monitor, to determine the source colourspace and video range;
- `Crop`, `Fade in`, and `Fade out`: do not change them casually without a creative or delivery requirement;
- black bars, crop lines, and subtitle-safe areas in the preview: check for cropped text, especially at the top, bottom, and tail.

`FACT-LOCAL` synthetic GUI readback: the source was 1280×720, Rec.709, 2D, video range 16–235; the interface showed scaling to 1920×1080 and black padding to fit DCI Flat 1998×1080. These values prove the interface feedback for this synthetic sample only. They are not a universal aspect-ratio or colour preset. If the result is wrong, return to the source record and cinema questionnaire and reassess the container and colour; do not approve by appearance alone.

### 2.4 Timeline and subtitles: avoid double rendering, displacement, and occlusion

Complete audiovisual subtitle review outside DCP-o-matic first, then decide the delivery form:

- **Picture with subtitles already rendered:** treat the subtitles as part of the picture; do not add a second subtitle track in the same language.
- **Separate subtitle-track version:** keep the picture free of the same subtitles; add the track only through a supported project path and check language, start/end times, and display area.
- **Undecided version:** leave it as `NOT-TESTED`; do not assume that a sidecar subtitle file is a cinema-playable deliverable.

On the content's `Timing` page, read back `Position`, `Full length`, `Trim from start`, and `Trim from end`. Use the timeline to visit the head, middle, tail, and shot changes. Check whether a subtitle begins after the speech, ends over the next shot, or collides with a picture card or dialogue subtitle. `FACT-LOCAL`: this run read back `Full length 00:00:04:00` and the positioning/trimming controls; the sample had no real subtitle track, so subtitle-track playback and double-rendering detection are `NOT-TESTED`.

**Rework path:** if double rendering or displacement is found, do not edit the finished DCP first. Determine whether the subtitle came from the picture or a separate track; correct segmentation and timing in the subtitle project; regenerate the synthetic MKV or subtitle track; then review the head, middle, tail, and special-glyph checkpoints again.

See the [subtitle working guide](appendix/subtitle-working-guide.md) for multimodal subtitle recognition, translation review, and delivery checks.

## 3. Audio: separate source-track inspection/mapping from DCP target output

`Content > Audio` and `DCP > Audio` answer different questions: the first checks the source track and its mapping for content already added to the project; the second checks the target channels that the DCP will output. Inspect the source first, then the target output; a readout on one page does not replace the judgment on the other.

### 3.1 `Content > Audio`: source-track inspection and mapping

1. **Input:** synthetic audio, the source-file record, the source-channel mapping table, and the channel requirement in the cinema questionnaire.
2. **Select/click:** In the project's content list, select the current synthetic content item, then click `Content > Audio` (or the `Audio` tab in the content view). Read back `Gain`, `Delay`, `Fade in`, and `Fade out`, and click `Show graph of audio levels...` to inspect the content-page level graph.
3. **Judge:** compare the source file's actual channel layout with the source mapping table and the channel requirement in the cinema questionnaire. Verify the mapping against the actual source record; do not describe target settings that were not read back on this page as source-page controls. If the source mapping needs correction, return to the source file or mapping record and work only from the confirmed source layout.
4. **Look/listen:** inspect peak, silence, and abrupt changes for each channel; listen for dialogue position, left-right placement, low-frequency anomalies, clipping, distortion, delay, and unintended resampling. A level graph does not replace formal sound-pressure measurement in the auditorium.
5. **Success signal:** the source file's actual layout agrees with the mapping record; each intended test signal reaches the expected channel in the level graph, with no unexplained silence or anomaly.
6. **Rework:** record the affected source channel and time node, correct the source file or source mapping, then add/analyse it again; do not hide a missing channel by raising overall volume.

`FACT-LOCAL`: After selecting the synthetic content item in this run, GUI readback showed `Content > Audio`, `Gain`, `Delay`, `Fade in`, `Fade out`, and `Show graph of audio levels...`. This synthetic graph records a content-page observation only; it does not prove the source-track layout or source-mapping edit. No independent click record exists for editing the source mapping, so that edit action is `NOT-TESTED` and is not presented as clicked.

### 3.2 `DCP > Audio`: target output channels

1. **Input:** the completed source-track judgment, the cinema questionnaire, and the independent project's DCP output requirement.
2. **Select/click:** In the project window, select the current independent DCP project and click `DCP > Audio`; read the DCP output `Channels`, `Processor`, `Language`, and related processing settings on this page only. Do not use the `Content > Audio` content-page readout as the target readout.
3. **Judge:** compare the target channel count/layout with the cinema questionnaire. `Channels: 6 - 5.1` is the target-page readout for this synthetic exercise, not a universal cinema default, and it does not mean that the source track is automatically the target output. If changing the target-channel control requires a manual action, that action has no independent click record in this run and is a manual-supported `NOT-TESTED` step.
4. **Look/listen:** first inspect target-output peaks, silence, and abrupt changes in the graph; then use Player at the head, middle, and tail to listen for channel position, audiovisual synchronisation, missing sound, and distortion. Player results do not replace auditorium test-playback.
5. **Success signal:** target output channel count/layout agrees with the cinema confirmation; DCP creation, Player readback, and structural verification all correspond to the same output configuration; no unexplained missing channel, clipping, delay, or resampling is present.
6. **Rework:** if the source page is wrong, return to `Content > Audio` and correct the source file/mapping; if the target page is wrong, reconfirm the target layout with the cinema, adjust the `DCP > Audio` target setting, and remake, play, and verify. Neither problem is fixed by changing overall volume or reusing the previous configuration.

`FACT-LOCAL`: This run's `DCP > Audio` readback showed `Channels: 6 - 5.1`, `Processor`, `Language`, and `Show graph of audio levels...`; the synthetic output was 48 kHz, 24 bit, 6-channel audio, with signal in the first two channels and silence in the other four. This value records the synthetic target output and structural observation only; it is not a source-track layout, source-mapping edit, dialogue-loudness, auditorium sound-pressure, or feature-channel acceptance conclusion.

## 4. DCP settings: container, standard, frame rate, bitrate, and item type

On the `DCP` page, read the metadata first and then decide from the cinema questionnaire:

- `Container` and `Resolution`: judge aspect ratio and resolution together with the cinema's receiving condition, source picture, and subtitle-safe area;
- `Frame Rate`: use the content record and cinema requirement; do not change speed without a basis;
- `Video bit rate for newly-encoded data`: this is an encoding setting, not a fixed pass line for every cinema;
- `Content Type`: do not mix a test exercise with a feature; this synthetic run used `Test`, while a feature designation must follow the actual release information;
- `Standard`: the synthetic interface used `SMPTE`; do not turn that sample choice into a universal default;
- `Markers...`: when a head, tail, or reel marker is needed, first confirm its purpose, CPL relationship, and cinema requirement; this test item did not set a feature-tail marker;
`FACT-LOCAL`: In main program 2.18.53, `DCP > Video` read back `Container / DCI Flat`, `Resolution / 2K`, `Frame Rate / 24`, and `Video bit rate / 150 Mbit/s`; the `DCP` page read back `Content Type`, `Standard`, and `Markers...`. These are interface values for this synthetic exercise and are not universal parameters.

## 5. Save, make the DCP, and locate the result

1. Choose `File > Save`, confirm the project directory and name, and save before starting the job.
2. Choose `Jobs > Make DCP`. The official Chapter 3 uses this menu; before encoding, the program checks the film and may show hints. `FACT-OFFICIAL`.
3. If `Hints` appears, read each reason. If a setting must change, click `Go back`, make the change, and run the checks again; click `Make DCP` only after deciding that the hints are acceptable. Continuing is not the same as passing the checks.
4. Watch the progress and stage statuses. `FACT-LOCAL` synthetic readback showed `Examining content OK`, `Analysing audio OK`, and `Transcoding PracticeGUI OK`; this proves stage completion for the synthetic exercise, not cinema playback.
5. **Success signal:** an independent DCP folder appears under the project folder, containing `ASSETMAP`, `CPL`, `PKL`, `VOLINDEX`, and the corresponding MXF tracks; record the file list. The official manual describes a separate output folder containing description files and MXF data. `FACT-OFFICIAL`.
6. **Rework:** if an error, persistent warning, missing file, or unclear output location occurs, retain the error summary and return to the relevant input, subtitle, audio, or DCP setting. Do not copy the package; do not place runtime logs or real outputs in the clean edition.

## 6. Player playback and complete verification

Open the synthetic DCP folder in DCP-o-matic Player and proceed in this order:

1. **Open and play:** confirm title, dimensions, frame rate, channels, subtitle status, and duration against the exercise record; click `Play` and inspect the first frame, middle, and last frame for picture and sound.
2. **Look/listen:** check stable framing, cropped text, legible blacks and highlights, channel position, synchronisation, missing sound, and distortion. A real cinema test must use the formal auditorium settings; Player cannot replace an auditorium check.
3. **Performance signal:** `FACT-LOCAL` Player read the synthetic DCP as 1998×1080, 24 fps, 6 channels, no subtitles, 4 seconds. One playback read 7 dropped frames, so this is only a performance issue to investigate, not a smooth-playback pass.
4. **Complete verification:** open `Tools > Verify DCP...`, confirm that `Verify picture asset details` is selected as required, and click `Verify`. `FACT-LOCAL` read the successful result `0 errors, 0 Bv2.1 errors, and 0 warnings.`; this covers the structural/integrity result for that synthetic package only.
5. **Report:** the verification dialog exposed `Save report as text...`, `Save report as HTML...`, and `Save report as PDF...`. The controls were seen but export was not clicked in this run, so export is `NOT-RUN`. In a real delivery, save one complete report and associate it with the package name, version, and verification time; the report must not contain sensitive real data.
6. **Rework:** record any error, warning, missing package reference, audiovisual anomaly, unreadable subtitle, or dropped-frame anomaly, correct it, remake the DCP, and verify again. A zero-error integrity check does not replace subtitle readability, listening, or auditorium playback.

## 7. Early dispatch, copying, cinema ingest, and auditorium re-check

This is an independent-copy delivery process:

1. Complete and dispatch the independent copy early; do not make a cinema promise of the day before or the day of the show the only plan. After arrival, contact the cinema promptly to arrange ingest. The delivery medium, partition, and filesystem still come from the cinema's reply; do not write one format as the default before confirmation.
2. Copy the independent DCP folder to the delivery drive. After copying, read every file back and compare size/hash or the integrity result supplied by the system; record the source directory and delivery-drive directory separately so that a transfer drive is not mistaken for a cinema-ingested package.
3. Run a complete verification from the copied directory before delivery. If an error, warning, missing file, or readback mismatch appears, do not hand over the drive; return to the input, subtitle, source-audio mapping, or DCP target setting for rework.
4. Ask cinema staff to confirm delivery close-out and ingestion to the target server/TMS, and to check the CPL title, version, language, and asset completeness. Schedule test-playback only after ingest is confirmed.
5. In the agreed auditorium, test-play with the formal show settings. Sample the head, middle, and tail, and replay the previously recorded complex-sound checkpoints because these positions can expose channel, synchronisation, or transition problems. Also check a reel change, dark scene, bright scene, top/bottom subtitle edges, dialogue lip sync, music-level transitions, and the tail-light transition. Record which version, which auditorium, who checked what and when, what was found, and the re-test result; mark unseen portions as not checked.
6. Visual checks include no stretching, no cropped text, focus, and visible dark detail. Listening checks include dialogue position, audiovisual sync, missing channels, and distortion. Phone video is only a locating aid and cannot replace luminance, chromaticity, channel, or sound-pressure measurement.
7. After a venue change, package change, re-transfer, or remake, repeat the relevant verification chain; do not reuse the previous round's confirmation record.

`FACT-OFFICIAL`: The DCP-o-matic manual explains copying the result to USB, a hard drive, or a network path, and separately describes disk-writing tools and filesystem differences. `FACT-OFFICIAL`: ISDCF, DCI, SMPTE, and Chinese official pages provide delivery recommendations, package integrity, track-file, audiovisual-environment, or test-chart material within different scopes; none replaces the others. Measurement requirements for ordinary projection rooms and LED rooms must not be mixed.

## 8. Evidence boundary for this chapter

Official public links: DCP-o-matic manual (`https://dcpomatic.com/manual/html/`), Chapter 3 new project (`https://dcpomatic.com/manual/html/ch03.html`), adding content (`https://dcpomatic.com/manual/html/ch03s02.html`), making a DCP (`https://dcpomatic.com/manual/html/ch03s03.html`), generated files (`https://dcpomatic.com/manual/html/ch14.html`), writing DCPs to disks (`https://dcpomatic.com/manual/html/ch20.html`), ISDCF delivery recommendations (`https://files.isdcf.com/papers/ISDCF-Doc3-Delivery-Recs.pdf`), DCI 1.5.1 (`https://documents.dcimovies.com/DCSS/release/1.5.1`), and SMPTE ST 429-3 (`https://pub.smpte.org/latest/st429-3/index.html`).

- `FACT-LOCAL`: main program 2.18.53 GUI readback and synthetic making; Player 2.18.37 playback and complete verification. Button names, results, and versions are recorded separately from this reader-facing chapter.
- `SIMULATED/CLI-EVIDENCE`: the separate synthetic CLI exercise is only for understanding containers, frame rate, channels, and structural verification; it does not replace GUI work, a cinema, or subtitle and listening acceptance.
- `NOT-TESTED`: no real subtitle track, no real source, no exported GUI verification report, and no cinema measurement or auditorium re-check were performed in this run.
- All parameters, titles, paths, timecodes, and files in this edition are synthetic or placeholders; this chapter contains no source material, original subtitle, real DCP, or cinema business data.