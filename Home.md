# D-Flash to EEPROM

Rebuild the emulated EEPROM (EEE) of a Freescale/NXP S12XE microcontroller from a raw D-Flash dump.

This is the tool locksmiths and automotive techs use after a programmer such as an Xhorse Multi-Prog, VVDI Prog, or similar has read the chip's 32 KB D-Flash. When the EEPROM partition is lost, the programmer can usually only give you that raw dump. This program replays the D-Flash journal and writes a file you program back into the **EEE / EEPROM** area, not into D-Flash.

The original decoder, by [Ben van Leeuwen Autotechniek](https://github.com/tomvleeuwen/dflash_to_eeprom), repaired BMW FRM3 modules on the MC9S12XEQ384. This fork, maintained by Jose Cantu (Auto Exodus), keeps that decoder, adds a desktop window, and adds module profiles for other S12XE layouts that public repair notes describe.

This wiki is written from the `master` branch of [BHGKing/dflash_to_eeprom](https://github.com/BHGKing/dflash_to_eeprom).

## This software is free

dflash_to_eee is free, open-source software under the BSD-3-Clause license. The license allows other people to redistribute the program, including for a fee. **The official version is free.** If someone charged you for it, you paid for something you could get free from the official page:

**[https://github.com/BHGKing/dflash_to_eeprom/releases](https://github.com/BHGKing/dflash_to_eeprom/releases)**

## Safety in one line

Keep a backup of the original dump. Writing a new partition erases D-Flash. Program the converted file into the EEE / EEPROM area, then read it back and check it. See [[Safety-and-Backups]].

## Supported at a glance

| Profile | Status | What you write |
| --- | --- | --- |
| `bmw_frm3` | Supported | 4 KB EEPROM (DFPART 0, ERPART 16) |
| `jlr_xf_bcm` | Supported | 2 KB EEPROM (DFPART 0, ERPART 8) |
| `bmw_frm_f_xet512` | Experimental | 4 KB assumed; not a confirmed map |
| `jlr_kvm` | Experimental | 2 KB; sector order in a raw 32 KB read is not confirmed |
| `bmw_cas4` | Not supported | Conversion is refused |

**Experimental** means the memory map is not confirmed. Do not program one until you have compared it with a known-good module of the same hardware. **Not supported** entries exist so the wrong module is refused instead of converted. Full details: [[Supported-Modules]].

## Quick links

* [[Installation]] — download the Windows exe, deal with “Windows protected your PC”, and check the SHA-256
* [[Quick-Start]] — read the D-Flash, convert, save, write back
* [[Using-the-GUI]] — window, menus, validation panel, and Verify this copy
* [[Command-Line]] — exact arguments
* [[Supported-Modules]] — chips, sizes, and partition numbers
* [[Adding-a-Profile]] — drop-in JSON profiles (always loaded as experimental)
* [[How-It-Works]] — the EEE journal and the 2 KB top-of-buffer mapping
* [[Troubleshooting]] — empty output, wrong profile, corrupt dumps
* [[Safety-and-Backups]]
* [[Releasing]] — version tags and the automatic release workflow
* [[FAQ]]
* [[License-and-Credits]]

Source code: [https://github.com/BHGKing/dflash_to_eeprom](https://github.com/BHGKing/dflash_to_eeprom)
