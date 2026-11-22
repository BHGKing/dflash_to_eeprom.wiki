# Supported modules

Every convertible profile uses the same S12XE hardware journal described in Freescale AN3490: 256-byte sectors, a two-word header, 63 records of a 16-bit address and a 16-bit data word. Tags seen in real FRM dumps are `0xFACF` for a data sector, `0xB800` for a programmed record, and `0xF800` for an empty record.

D-Flash on the MC9S12XE series is **32 KB** (128 sectors). The EEPROM size is the **partition**, not a second copy of that 32 KB.

**Supported** means the geometry was checked against the sources cited on the built-in entry, not guessed. **Experimental** means the map is not confirmed — the profile still has assumption text, and you should not program the result until you have compared it with a known-good module of the same hardware. **Not supported** means conversion is refused, so the wrong module is not turned into a file that looks like EEPROM.

The table below is from the built-in list in `dflash_eee/profiles.py`. There is no `profiles/` folder of JSON files in the repository; shops can add their own, and those always load as experimental. See [[Adding-a-Profile]].

## Profile table

| Profile id | Menu label | Status | MCU | D-Flash | EEE to write | DFPART | ERPART | Conversion |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `bmw_frm3` | BMW / Mini - FRM3 footwell (supported) | Supported | MC9S12XEQ384 | 32 KB (32768) | 4 KB (4096) | 0 | 16 | Yes |
| `jlr_xf_bcm` | Jaguar - XF BCM / BCMB (supported) | Supported | MC9S12XE (XET256 reported; same 32 KB D-Flash family) | 32 KB (32768) | 2 KB (2048) | 0 | 8 | Yes |
| `bmw_frm_f_xet512` | BMW - FRM F-series XET512 script (experimental) | Experimental | MC9S12XET512 (programmer script name) | 32 KB assumed | 4 KB assumed | 0 (not confirmed) | 16 (not confirmed) | Yes |
| `jlr_kvm` | Jaguar / Land Rover - KVM / RFA (experimental) | Experimental | MC9S12XEQ384 (some RFA masks are XET256) | 32 KB raw read | 2 KB (2048) | 16 | 8 | Yes |
| `bmw_cas4` | BMW - CAS4 / CAS4+ (not this tool) | Not supported | MC9S12XDP512 (CAS4 v1) or MC9S12XEP100 (CAS4+ / v2) | — | — | 128 | 0 | No |

DFPART is user D-Flash sectors. ERPART is EEE pages. Each sector or page is 256 bytes, so ERPART 16 is 4 KB and ERPART 8 is 2 KB.

The 2 KB images (`jlr_xf_bcm` and `jlr_kvm`) are the **top** 2 KB of the chip's 4 KB EEE buffer (bytes `0x800`–`0xFFF`, global `0x13_F800`–`0x13_FFFF`), not the first 2 KB. See [[How-It-Works]].

## `bmw_frm3` — BMW / Mini FRM3 (supported)

BMW and Mini FRM3 / FRM3R footwell modules whose programmer script is the E-series MC9S12XEQ384 (VVDI: FRM-E-SERIES-XEQ384). A published walk-through uses an E71. If the programmer identifies the part as F-series MC9S12XET512, use the experimental F-series profile instead.

The whole 32 KB D-Flash is the EEE journal for a 4 KB emulated EEPROM. When the partition is lost the programmer can only read the raw 32 KB; replaying it rebuilds the 4 KB image the module used to expose as EEPROM.

**Write-back:** set user D-Flash = 0 sectors and EEE = 16 sectors (4 KB). That erase destroys the D-Flash copy, so keep the original dump. Program the file into the EEE / EEPROM area, not back into D-Flash, and verify the read-back. The image does not clear fault memory, short-circuit counters, mileage, or checksums.

This is the only profile that decodes VIN, dates, and part-number fields. Those offsets were checked on the FRM samples in `ci/` and are not applied to other modules.

## `jlr_xf_bcm` — Jaguar XF BCM / BCMB (supported)

Jaguar XF (X250) front BCM and rear BCMB. Published part numbers include rear BCMB CX23-14D628-AE / AF and the later DX23 units, and front modules in the 14B476 part family. This is **not** the KVM/RFA.

The XF BCM gives the entire 32 KB D-Flash to the EEE journal and emulates 2 KB (ERPART 8). The 2 KB file is the top of the 4 KB buffer, words 1024–2047.

**Write-back:** partition to EEE = 8 × 256 (2048 bytes) and user D-Flash = 0, then write this 2 KB file to EEPROM, not to D-Flash. Verify the read-back. Key programming and configuration can still require JLR SDD.

If a dump's record addresses also use the bottom half of the 4 KB buffer, this profile will not produce a usable 2 KB image, and the Validation panel will tell you to try the 4 KB profile. The opposite mistake (a 2 KB Jaguar dump opened as FRM3) used to produce an empty file; the window now explains the mismatch instead. See [[Troubleshooting]].

## `bmw_frm_f_xet512` — BMW FRM F-series XET512 script (experimental)

Footwell modules that VVDI Prog lists under FRM-F-SERIES-XET512 rather than FRM-E-SERIES-XEQ384. The same VVDI note also labels mask 2M25J as 9S12XEQ384, so the die name is not settled.

It runs the same S12XE journal replay as FRM3. No FRM3 VIN or part-number fields are decoded.

**Write-back:** do not program the image unless the programmer's own partition screen shows 4 KB EEE and 0 user D-Flash. If it shows another size, stop and keep the backup.

**Why it is experimental:** no public repair note used in the profile states the F-series script's D-Flash size, EEE size, or DFPART/ERPART. The numbers are copied from the E-series FRM3 so a tech can compare them with the programmer. They are not a confirmed F-series memory map.

## `jlr_kvm` — Jaguar / Land Rover KVM / RFA (experimental)

Keyless Vehicle Module / Remote Function Actuator on Jaguar and Land Rover, the module programmer menus call KVM or RFA. Not the XF body BCM.

Published partition is 4 KB user D-Flash plus 2 KB EEE (DFPART 16, ERPART 8). A healthy locked module does not yield a plain EEE image; the chip has to be unlocked first. The profile replays a raw 32 KB read into a 2 KB image, using the same top-of-buffer window as the XF BCM.

**Write-back:** unlock before reading (Xhorse notes the security byte FC). The published write-back partition is D-Flash 4 KB and EEPROM 2 KB. Do not program this image until it has been compared with a known-good module of the same hardware. Verify after writing.

**Why it is experimental:** sources agree on 4 KB user D-Flash and 2 KB EEE, but they do not say whether those 16 user sectors sit at the start or the end of a raw 32 KB dump. This profile therefore scans all 128 sectors. Sectors that are not EEE records are warnings, not hard errors, because user D-Flash is expected to be inside the same file. Unknown commands inside a real EEE sector are still errors. The 2 KB output is unverified against a KVM dump.

## `bmw_cas4` — BMW CAS4 / CAS4+ (not supported)

BMW CAS4 and CAS4+ access modules. Not an FRM, and not an EEE journal of the FRM kind.

CAS4 version 1 (MC9S12XDP512, mask 1L15Y) stores its data in a real EEPROM, not in S12XE D-Flash emulation. CAS4+ / version 2 (MC9S12XEP100, masks 5M48H and 1N35H) is partitioned as 32 KB of user D-Flash and no EEE. Replaying this tool's EEE journal against either file would invent an image the module does not use.

Conversion is disabled. Do not write a file from this tool to a CAS4 or CAS4+.

## Sources used for these profiles

* [AN3490, Overview of the MC9S12XE Emulated EEPROM](https://www.nxp.com/docs/en/application-note/AN3490.pdf)
* [AN3743](https://www.nxp.com/docs/en/application-note/AN3743.pdf) (ERPART taken from the top of the 4 KB buffer)
* [UPA-S MC9S12XEQ384 footwell manual](https://www.ecupinout.com/public/STD_FRM_MCU-9S12XEQ384_OSC8_4.75v_ConnStd4.pdf)
* [Xhorse MC9S12XE partition notes](https://www.xhorsevvdi.com/service/tips-and-info-about-mc9s12xe-chip.html)
* [VVDI Prog FRM E-series / F-series scripts](http://blog.vvdishop.com/repair-bmw-frm3-xeq384-with-vvdi-prog/)
* [Jaguar XF BCM repair using this decoder](https://www.jaginfo.org/threads/bcm-repair.117049/page-7)
* [Jaguar XF 2 KB partition](https://www.jaginfo.org/threads/problem-with-jaguar-xf-key-not-found.117470/page-4)
* [Jaguar XF BCMB MC9S12XET256](https://www.jaginfo.org/threads/bcmb-dump-rewrite.118137/)
* [CG100 KVM partition DFLASH 4K / EEPROM 2K](https://blog.uobdii.com/jaguar-land-rover-kvm-reset-cg100-can-read-write-9s12xeq384/)

Each built-in profile stores the full citation list in the module panel and in `dflash_eee/profiles.py`.
