# DCP Files

> Section group: Copies and venues

## Checklist

- [ ] First ask the cinema for delivery parameters: server / TMS, who imports, DCP standard (SMPTE / Interop), aspect ratio container, resolution, frame rate, audio channels, language
- [ ] Confirm subtitles: external subtitle track, or only a version with burned-in subtitles
- [ ] Confirm delivery method: interface, partition, file system, latest import time, and whether a test playback can be run with the production settings
- [ ] Render with DCP-o-matic: check the source audio track under Content > Audio and the target channels under DCP > Audio
- [ ] Verify specifications (commonly used on this machine: 2K Flat 1998×1080, 24 fps, J2K 150 Mbit/s, 5.1 48 kHz 24-bit, FTR)
- [ ] Set opening/end credits, CPL markers, and credit marks according to the distribution information; label the test DCP and feature DCP separately
- [ ] After rendering, run dcp verify: frame count, hashes, PKL / CPL consistency
- [ ] Make the delivery drive MBR single-partition ext3 (cinema TMS cannot read exFAT); most recent real-world test: drive shipped to cinema was not recognized → format as ext3 → create DCP on Mac → transfer via rsync to Linux computer → write from Linux to ext3 drive → verify and ship
- [ ] Before shipping the drive, first confirm with the cinema what format their machine recognizes; it only counts if it can be read on their machine
- [ ] Read back the entire package, check file sizes and hashes one by one; have the cinema do a test playback with production settings
- [ ] After changing auditoriums, packages, or re-transferring, repeat the entire chain
- [ ] Use a resumable method for large file transfers; after an interruption, check the sizes of transferred files one by one
- [ ] Unmount the disk before removing it

## Flower Moon Notes

- Most recent DCP: drive shipped to cinema was not recognized; after formatting the drive as ext3, created the DCP on a Mac, transferred it via rsync to a Linux computer, and then had Linux write it to the ext3 drive.
- The DCP drive for La Bola Negra reads/writes normally on a computer, but cinema TMS cannot read it: the drive was exFAT. After changing it to MBR single partition, ext3, it was recognized.
- Example DCP parameters for Taylor Swift Eras Tour: 2K SMPTE OV FTR, 1998×1080, 24 fps, 150 Mbit/s J2K, 5.1 / 48 kHz / 24-bit PCM, 360,194 frames (04:10:08:02), 6 files, about 292 GB, encoding time 6 hours 21 minutes.
- After changing the gain on the audio track in the same package (×1.4962, +3.5 dB, loudness −17.4 LUFS, true peak −0.9 dBFS), re-rendering requires recalculating and re-signing PKL / CPL; CPL is 16,412 bytes.
- This package once reported a hash mismatch between PKL / CPL and the audio track asset; it passed after re-signing CPL / PKL.
- Unplugging the drive mid-transfer (without unmounting) → USB disconnect, journal abort, JBD2 I/O error; after cleaning up the leftovers with umount -l, re-transfer.
- Multichannel DCP compatibility: to ensure compatibility, the DTS 7.1 channels were removed, leaving only 5.1; remuxing from the original disc reduced the size by about one-third; the conclusion is that integrity must be verified after rendering.

## Practice

The cinema says, "We can't read the DCP you sent," while the drive reads/writes normally on a computer. What should you check first?

- Have the cinema reinsert it once
- First ask about the drive's partition / file system and the cinema's server type; change to MBR single partition ext3, re-transfer, and test playback
- Immediately compress the files and transfer them again

**Answer**: First ask about the drive's partition / file system and the cinema's server type; change to MBR single partition ext3, re-transfer, and test playback
- Have the cinema reinsert it once — Reinserting does not solve a format issue.
- First ask about the drive's partition / file system and the cinema's server type; change to MBR single partition ext3, re-transfer, and test playback — Correct. This has actually happened twice: exFAT could not be read by TMS, and it was recognized after changing to MBR single partition ext3; most recently, the drive shipped to the cinema was not recognized, and it could only be read after formatting as ext3 and writing from Linux. First align the drive format and import conditions.
- Immediately compress the files and transfer them again — Transferring again in the same format gives the same result.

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
