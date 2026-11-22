# Safety and backups

The window shows this reminder at all times:

> Keep a backup of the original dump. Write the new file to the EEE / EEPROM partition, not back to D-Flash, and read it back to verify. This tool does not clear fault memory, counters or checksums.

**Help → Safety notes** repeats that text plus the write-back notes for the module you have selected.

## Keep the original D-Flash dump

Make a copy of the raw 32 KB D-Flash read before you convert, partition, or program anything. Keep that copy somewhere you will not overwrite.

Writing the EEPROM partition **erases D-Flash**. If the converted file is wrong, the journal on the chip is already gone, and the only way back is the backup dump.

Do not convert, then overwrite the only copy of the dump with the EEPROM file.

## Program the EEE area, not D-Flash

The output of this tool is an emulated-EEPROM image (2 KB or 4 KB, depending on the profile). It is not a new 32 KB D-Flash image.

On the programmer:

1. Set the partition the profile calls for (see [[Supported-Modules]] and the Write-back section in the window).
2. Program the converted file into the **EEE / EEPROM** area.
3. Do **not** write that small file back into D-Flash.

A wrong profile, or a dump taken after the D-Flash was already overwritten, produces a file that looks like an EEPROM and is still wrong.

## Verify before you return the module

Read the EEPROM back after programming and compare it with the file you saved. Check anything the Validation panel decoded (on FRM3, that includes the VIN). If the read-back does not match, stop and go back to the original dump.

If the conversion reported errors or marked the dump corrupt, the window asks you to confirm before saving. Treat that image as untrusted.

## Experimental and refused modules

* **Experimental** profiles (`bmw_frm_f_xet512`, `jlr_kvm`, and every drop-in JSON profile) are not confirmed memory maps. Do not program one until you have compared it with a known-good module of the same hardware.
* **Not supported** (`bmw_cas4`) is refused on purpose. Do not invent an EEPROM file for a CAS4 or CAS4+ with this tool.

## What this tool does not fix

This tool only rebuilds the EEE image from the D-Flash journal. It does not:

* clear fault memory
* reset short-circuit counters
* change mileage
* correct or recalculate checksums
* program keys or run dealer software

After an FRM3 is back in the car, clear the fault memory. Reset short-circuit counters separately when the module needs that. Jaguar work can still require JLR SDD for keys and configuration.

## Data in the dump

A D-Flash dump can contain the VIN, mileage-related data, and other module contents. Treat it like customer data. Do not post it in a public issue or commit it to a repository.
