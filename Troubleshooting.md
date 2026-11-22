# Troubleshooting

## The EEPROM file is empty, or Save is disabled

The usual cause is a **wrong profile** for the record addresses in the dump, not a blank chip.

Each record's address is a word index in the chip's 4 KB EEE buffer. A 2 KB partition (ERPART 8) only uses the **top** 2 KB of that buffer (bytes `0x800`–`0xFFF`). If the tool is set to a 2 KB profile but the records live in a different slice, none of them land in the window.

When that happens, the Validation panel reports an error in this form:

* *N record(s) are outside this profile's EEE window and were not written.*
* *No record landed in the window, so there is no EEPROM image to save.*
* *Those addresses belong in the top X bytes of the 4 KB EEE buffer (ERPART Y). Try PROFILE.*

The suggestion prefers a **supported** built-in profile with that ERPART, for example **Jaguar XF BCM / BCMB** for a 2 KB window or **BMW / Mini FRM3** for a 4 KB window. Switch to the profile it names, convert again, and check the image size (2048 or 4096 bytes).

Older builds could write a 2 KB file of `0xFF` in this situation. Current `master` does not save an image when no record landed.

The two-argument command line always uses `bmw_frm3` (4 KB). A Jaguar XF BCM dump needs `--profile jlr_xf_bcm`.

## Wrong size

Under the drop area, and in the Validation panel:

* **Wrong size: N bytes. PROFILE needs 32768 bytes.** — the file is shorter than the scan window. Conversion does not run. Read the whole 32 KB D-Flash, not an EEPROM area or a truncated copy.
* **Wrong size: N bytes. PROFILE expects 32768. Extra bytes are ignored.** — the file is longer than 32 KB. The first 32 KB is still replayed. That is a warning, not a hard failure, unless you use `--strict`.

Every built-in convertible profile expects a 32768-byte D-Flash dump. If you have a 2 KB or 4 KB file, you are probably looking at an EEPROM image (already converted, or read from the EEE area), not a D-Flash dump.

## Unrecognized layout / no `0xFACF` sectors

*Unrecognized D-Flash layout: no sector header 0xFACF.*

The file does not look like an S12XE EEE journal. Typical causes:

* It is not a D-Flash dump (wrong area, wrong chip, or a P-Flash / EEPROM file).
* The dump was taken after the partition was already rewritten, so the journal is gone.
* The module is not this journal at all (for example CAS4 / CAS4+). The CAS4 profile refuses conversion for that reason.
* For a locked KVM/RFA, the chip may need to be unlocked before a usable read (Xhorse notes security byte FC).

## “N sector(s) are not S12XE EEE records”

Some 256-byte sectors do not have a `0xFACF` or erased/ready header.

* On **FRM3** and **XF BCM**, unknown sectors are **errors**. The image may still appear, but it is marked corrupt. Read the rest of the panel before you save.
* On **KVM**, unknown sectors are **warnings**, because 4 KB of user D-Flash is expected in the same 32 KB file. Unknown commands inside a real EEE sector are still errors.

The sector counts line (*valid, current, ready, erased, unrecognized*) is a summary of the same scan.

## Unknown command codes

*N record(s) have an unknown command code.* means a record's top bits were not `0xB800` (programmed) or `0xF800` (empty). The dump is marked corrupt. Do not program the result unless you know why those words are there.

## Converted with errors or marked corrupt

The window will still let you save after you confirm **Save this image anyway?** The image may be wrong. Keep the original dump. If you do program it, write the EEE partition only and verify the read-back.

`--strict` on the command line exits with status 2 in this situation, and also when the file length is not exactly the profile's D-Flash size.

## Journal warnings

These are warnings, not always fatal:

* No new (ready) blocks found
* No last (half-full) block found, or more than one last block
* More than one set of new blocks
* Last used block not followed by new blocks; using new blocks as reference
* No last or new blocks, using the longest chain of empty blocks

The replay still runs, using the rules in [[How-It-Works]]. Treat a journal that needed the fallback (“longest erased run”) with extra care, and compare with a known-good module if you can.

## Profile changed, previous image cleared

If you change the module list after a conversion, the previous EEPROM image is discarded. Convert again before saving. That is intentional, so you do not write a 4 KB FRM3 image after switching to a Jaguar profile, or the other way around.

## VIN or part numbers look wrong

VIN, dates, and part numbers are decoded **only for `bmw_frm3`**, and only from the rebuilt 4 KB image, using offsets from the original FRM3 decoder. Other profiles do not show those fields. Garbage in those lines on an FRM3 dump is a sign the image may be wrong or the EEPROM was already damaged. The original tool also warned techs to check the VIN.

## Verify this copy cannot check

* **Running from source** — there is no published exe to hash. That is normal for `python3 gui.py`.
* **No release tag embedded** — a local `build.cmd` exe, or any build not produced by the release workflow. Compare a hash yourself only if you have a published `SHA256SUMS.txt` you trust.
* **Could not download SHA256SUMS.txt** — network, timeout (a few seconds), or the release file is missing. Compare with `Get-FileHash` or `certutil` against the release page by hand. See [[Installation]].
* **Mismatch** — do not run that file as if it were the official build. Download the official exe again, or build from the published tag.

## “Windows protected your PC”

Expected for the unsigned official exe. It is not a checksum failure. Check the SHA-256, then **More info** → **Run anyway**. See [[Installation]].

## Drop-in profile did not appear

The JSON must sit in a `profiles` folder next to the working directory or next to the exe, the `id` must be unique, and the file must pass the checks in [[Adding-a-Profile]]. The module panel lists load errors under **Drop-in profile problems**.

## Conversion disabled

The CAS4 / CAS4+ profile, or a drop-in marked unsupported, cannot be converted. The button reads **Conversion disabled**. That is not a bug.
