# DCP Files

> Section group: Copies and venues

## Checklist

- [ ] First ask the cinema for delivery parameters: server / TMS, who imports, DCP standard (SMPTE / Interop), aspect ratio container, resolution, frame rate, audio channels, language
- [ ] Confirm subtitles: whether the cinema wants an external subtitle track or only a version with burned-in subtitles
- [ ] Subtitle styling is the most frequent failure: for burned-in text use an external ASS, and do not treat it as libass — in 2.18.37 native burn-in ignores the \s1 strikethrough, top alignment / color work, but font size and margins differ from libass; catch strikethrough and similar styles before rendering, not after
- [ ] Subtitle timing: external ASS needs Position=0, Sequence=0, Burn=1 (by default it is appended at the end of the picture); Length is counted at 96,000 ticks/second, not 24 fps and not 48,000; get it wrong and subtitles stop halfway while verify still passes
- [ ] Timeline check: source fps, output fps and trims line up; do not change the source VideoLength because the output frame rate changed; CPL frame count must match the running time (e.g. 360,194 frames = 04:10:08:02)
- [ ] After cloning a project, re-read FFEC / FFMC against the current cut and edit rate; add missing markers before encoding, not after rendering
- [ ] Render with DCP-o-matic: check the source audio track under Content > Audio and the target channels under DCP > Audio; state≥32 uses <Gain input= output=>, and old <Map> elements are ignored and produce silence
- [ ] Verify specifications (commonly used on this machine: 2K Flat 1998×1080, 24 fps, J2K 150 Mbit/s, 5.1 48 kHz 24-bit, FTR)
- [ ] After rendering, read actual MXF frames: look at one subtitle frame at the start, middle and end, checking text and key styling; check-subs is only a brightness heuristic and misfires on white scenery or colored / top-aligned text
- [ ] After rendering, run dcp verify: frame count, sizes, hashes and PKL / CPL must all match; a full package check takes 3–4 hours, do not run two at once
- [ ] After changing CPL / PKL (audio gain, markers), recalculate hashes and re-sign, and refresh the AssetMap Length; otherwise the TMS reports CPL corrupt
- [ ] Use the delivery-drive format the recipient accepts: the Taylor Swift drive was exFAT and the cinema TMS could not read it; it was read after switching to MBR single-partition ext3 written from Linux; ask what the recipient's machine accepts before shipping
- [ ] Read back the entire package and verify file sizes and hashes one by one; have the cinema do a test playback with production settings
- [ ] After changing auditoriums, packages, or re-transferring, repeat the entire chain; use resumable transfer for large files and check transferred sizes after an interruption; unmount the disk before removing it

## Flower Moon Notes

- Subtitle styling test: in an 8-second 2K test rendered with 2.18.37 native ASS, the \s1 strikethrough had 0 pixel difference from an identical plain line (libass renders it correctly); top alignment / yellow work, but font size and margins differ from libass; a fully passing package verify does not mean the styling is right.
- Subtitle timing test: in 2.18.37 both Position and Length use 96,000 integer ticks/second; the last ASS cue at 9218.79 s ↔ Length 885,003,840. Counting at 48,000 burns only half and verify still passes.
- Timeline and markers: source VideoLength keeps the source frame count; output frame rate is set by FrameRateChange; cloning a project does not update old FFEC / FFMC.
- Taylor Swift Eras Tour DCP: 2K SMPTE OV FTR, 1998×1080, 24 fps, 150 Mbit/s J2K, 5.1 / 48 kHz / 24-bit PCM, 360,194 frames (04:10:08:02), 6 files, about 292 GB, encoding time 6 hours 21 minutes.
- After changing the gain on the same package (×1.4962, +3.5 dB, −17.4 LUFS, true peak −0.9 dBFS) and re-rendering, recalculate and re-sign PKL / CPL; CPL is 16,412 bytes.
- Taylor Swift delivery drive: exFAT reads/writes fine on a computer, but the cinema TMS could not read it; it was recognized after switching to MBR single-partition ext3 written from Linux.
- Unplugging the drive mid-transfer (without unmounting) → USB disconnect, journal abort, JBD2 I/O error; after cleaning up the leftovers with umount -l, re-transfer.
- Multichannel DCP compatibility: to ensure compatibility, the DTS 7.1 channels were removed, leaving only 5.1; remuxing from the original disc reduced the size by about one-third; the conclusion is that integrity must be verified after rendering.

## Practice

After rendering, dcp verify returns 0 errors, but on spot-check the subtitle strikethrough is missing and the font size and margins differ from the ASS. What should you check first?

- Run verify again; if it passes, use this version
- Read early, middle and late frames from the actual MXF to check the text and key styling; 2.18.37 native ASS burn-in ignores the \s1 strikethrough, and although top alignment / color work, font size and margins differ from libass
- Check the check-subs result

**Answer**: Read early, middle and late frames from the actual MXF to check the text and key styling; 2.18.37 native ASS burn-in ignores the \s1 strikethrough, and although top alignment / color work, font size and margins differ from libass
- Run verify again; if it passes, use this version — verify only checks structure and hashes, not subtitle styling; 0 errors in the package does not mean the styling is right.
- Read early, middle and late frames from the actual MXF to check the text and key styling; 2.18.37 native ASS burn-in ignores the \s1 strikethrough, and although top alignment / color work, font size and margins differ from libass — Correct. Styling has to be checked on real frames; strikethrough is known not to render, so catch such styles beforehand.
- Check the check-subs result — check-subs is only a brightness heuristic; white scenery or colored / top-aligned text causes misjudgement and cannot prove the styling.

## Practice

After burning subtitles into the picture, they only cover the second half of the film (or are all squeezed at the end). What should you check first?

- The external ASS Position and Length: Position=0, Sequence=0; Length counts at 96,000 ticks/second, not 24 fps and not 48,000
- Change the output frame rate to 24 fps and render again
- Delete half of the subtitle lines

**Answer**: The external ASS Position and Length: Position=0, Sequence=0; Length counts at 96,000 ticks/second, not 24 fps and not 48,000
- The external ASS Position and Length: Position=0, Sequence=0; Length counts at 96,000 ticks/second, not 24 fps and not 48,000 — Correct. By default external subtitles are appended at the end of the picture; Length is in 96,000 ticks/second, and miscalculating it burns only half while verify still passes.
- Change the output frame rate to 24 fps and render again — Frame rate is not the cause here; check the subtitle Position / Length first.
- Delete half of the subtitle lines — Line count is not why the subtitles cover only part of the film.

## Practice

The Taylor Swift delivery drive was shipped to the cinema and the TMS could not read it, although the drive reads/writes normally on a computer. What is the cause and the fix?

- The drive is exFAT, which the cinema TMS does not recognize; change it to MBR single partition ext3, write from Linux, and ship again
- The files on the drive are corrupted; copy them again
- Ask the cinema to reinsert the drive

**Answer**: The drive is exFAT, which the cinema TMS does not recognize; change it to MBR single partition ext3, write from Linux, and ship again
- The drive is exFAT, which the cinema TMS does not recognize; change it to MBR single partition ext3, write from Linux, and ship again — Correct. That drive was exFAT: a computer could read it but the TMS could not; it was recognized after changing to MBR single partition ext3.
- The files on the drive are corrupted; copy them again — The computer reads and writes normally, so the files are not corrupted.
- Ask the cinema to reinsert the drive — Reinserting does not solve a format issue.

## Practice

After adjusting the 5.1 audio track gain and re-rendering, verify reports that the PKL / CPL hashes do not match the audio asset. What should you do first?

- Revert to the original audio track and give up on adjusting the volume
- Recalculate the PKL / CPL hashes and re-sign, then read back and verify; do not touch the already verified picture assets
- Delete only the PKL and let the cinema regenerate it

**Answer**: Recalculate the PKL / CPL hashes and re-sign, then read back and verify; do not touch the already verified picture assets
- Revert to the original audio track and give up on adjusting the volume — Adjusting the volume itself is not the problem; the problem is that the manifest hashes were not recalculated after the change.
- Recalculate the PKL / CPL hashes and re-sign, then read back and verify; do not touch the already verified picture assets — Correct. When only the audio track is changed, re-sign CPL / PKL and verify against the actual file hashes; this time it passed only after re-signing.
- Delete only the PKL and let the cinema regenerate it — The cinema will not sign it for you; a missing PKL will directly fail verification.

## Practice

A 292 GB DCP is being transferred from a Mac to a playback drive and the connection drops halfway through. How should you handle it?

- Start over and transfer it again to avoid corrupted files
- Check the sizes and hashes of the transferred files, resume the remaining transfer, and verify the entire package after completion
- Rename the unfinished files and keep using them

**Answer**: Check the sizes and hashes of the transferred files, resume the remaining transfer, and verify the entire package after completion
- Start over and transfer it again to avoid corrupted files — Re-transferring 292 GB is too costly and unnecessary.
- Check the sizes and hashes of the transferred files, resume the remaining transfer, and verify the entire package after completion — Correct. After an interruption, resume; once the transfer is complete, check each file's size / hash one by one, then run verify.
- Rename the unfinished files and keep using them — A partial file cannot be renamed and passed off as complete; playback will break.
