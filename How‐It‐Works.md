# How it works

This page is for techs who want to know what the replay is doing, including why a 2 KB Jaguar image is not the first 2 KB of a 4 KB file. You do not need it to run the tool.

The control flow is the 2017 FRM3 decoder, parameterized by a module profile. Freescale [AN3490](https://www.nxp.com/docs/en/application-note/AN3490.pdf) supplies the geometry. The tag values themselves (`0xFACF`, `0xB800`, `0xF800`) are the ones in the checked dumps. AN3490 describes the header and the address/data record; it does not print those tags.

## The D-Flash journal

D-Flash is used as a circular journal of EEPROM updates, not as a straight copy of the EEPROM.

* The MC9S12XE D-Flash in these profiles is 32 KB, which is 128 sectors of **256 bytes**.
* Each sector starts with a **two-word (4-byte)** header.
* The remaining 252 bytes hold **63 records**. Each record is a 16-bit address word plus a 16-bit data word.

A word in emulated EEPROM starts erased (`0xFFFF`) and changes when a later record names it. Sector order matters: the tool starts just after the end of the journal and walks forward, wrapping around, so older updates are applied first and newer ones overwrite them.

## Sector headers and record tags

| What you see | Meaning in this decoder |
| --- | --- |
| Header starts with `0xFACF` | Data sector (valid EEE journal sector) |
| Header `0xFFFF` / `0xFFFF` | Erased sector |
| Header `0xFFFF` / `0xFFFE` (`FFFFFFFE` in the FRM dumps) | Sector prepared as the next one to write (a “ready” or “new” sector) |
| Record address bits `0xB800` | Programmed record; the low 11 bits are the EEE word address |
| Record address bits `0xF800` | Empty record |
| Anything else in those top bits | Unknown command; the dump is marked corrupt |
| Any other sector header | Unknown block type (error, or a warning on the KVM profile) |

The top bits of the address word are the record state (`CMD_MASK` is `0xF800`). The low 11 bits are the word address in the 4 KB buffer (next section).

An empty record (`0xF800`) marks that sector as the **current** one, but it does **not** stop the scan of that sector. Later records in the same sector are still applied. The sample set depends on this, so it is intentional.

## Finding the end of the journal

A sector that still has empty record slots is the current one and should sit just before the prepared (ready) sectors. The decoder:

1. Looks for the run of ready / prepared sectors and treats the sector before them as the end.
2. If that is missing, uses the single half-full (“last”) sector.
3. If neither marker is trustworthy, uses the longest run of erased sectors as the prepared gap.

If both a last sector and a ready-sector run are present but disagree, and the last sector is not followed by the ready sectors, the tool warns and uses the ready sectors as the reference.

The Validation panel reports this as *Journal ends at sector N* and one of:

* Ready sectors mark the end of the journal.
* The half-full sector marks the end of the journal.
* No ready or half-full sector; used the longest erased run.

## Partitions: DFPART and ERPART

The chip splits D-Flash into user D-Flash and emulated EEPROM with two numbers:

* **DFPART** — user D-Flash sectors (256 bytes each)
* **ERPART** — EEE pages (also 256 bytes each)

AN3490's size rule, as implemented here: `(128 - DFPART) / ERPART` must be at least 8. When ERPART is 1, at least 12 D-Flash sectors must remain for EEE. ERPART 0 is the documented “no EEE” partition and requires every sector to be user D-Flash (DFPART 128). That is why CAS4+ is refused: it is 32 KB user D-Flash and no EEE.

Examples:

* FRM3: DFPART 0, ERPART 16 → all 32 KB backs a 4 KB EEPROM
* XF BCM: DFPART 0, ERPART 8 → all 32 KB backs a 2 KB EEPROM
* KVM (published): DFPART 16, ERPART 8 → 4 KB user D-Flash plus 2 KB EEPROM

Writing a new partition **erases D-Flash**. Convert first, keep the original dump, then partition and program the EEPROM.

## Why a 2 KB image is the top of a 4 KB buffer

This is the piece that used to produce an empty file when a Jaguar dump was converted with the wrong mapping.

AN3490 Figure 2: the EEE buffer RAM is 16 regions of 128 words, **4 KB** total, at global `0x13_F000`–`0x13_FFFF`. Each journal record stores the **word index in that 4 KB buffer**, not an offset from the start of the enabled slice.

AN3743 Figure 6 numbers those regions from the **top**. ERPART 1 occupies `0x13_FC00`–`0x13_FFFF`. A larger ERPART grows downward:

| ERPART | EEE size | First word in the buffer | Byte offset in a 4 KB image | Global range |
| --- | --- | --- | --- | --- |
| 16 | 4 KB | 0 | `0x000`–`0xFFF` | `0x13_F000`–`0x13_FFFF` |
| 8 | 2 KB | 1024 | `0x800`–`0xFFF` | `0x13_F800`–`0x13_FFFF` |
| 1 | 256 bytes | 1920 | `0xF00`–`0xFFF` | `0x13_FC00`–`0x13_FFFF` |

So for the Jaguar XF BCM (ERPART 8), every valid record address lands in the **upper** 2 KB. The output file is those 2048 bytes, not the lower half. If you take a 4 KB FRM3-style replay of the same dump, the upper half (`0x800`–`0xFFF`) is the 2 KB BCM image.

If you pick a 2 KB profile but the records also use addresses in the bottom half, those records are outside the window. If you pick a 4 KB profile and the records are only in the top 2 KB, the lower half of the 4 KB file stays `0xFF` and you have the wrong size to program. When no record lands in the selected window, the tool refuses to save an empty image and suggests a supported profile whose ERPART matches the addresses. See [[Troubleshooting]].

## What the tool does not do

It does not talk to the programmer or the car. It does not clear fault memory, short-circuit counters, mileage, or checksums. It does not invent a memory map for a module whose journal is not this S12XE EEE format.
