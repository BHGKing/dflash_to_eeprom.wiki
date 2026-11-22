# Quick start

This is the usual shop workflow. Read [[Safety-and-Backups]] before you write anything back to a module.

## 1. Read the D-Flash

On the programmer (Xhorse Multi-Prog, VVDI Prog, or similar), identify the MCU and read the **raw D-Flash**.

When the EEPROM partition is lost, the programmer often cannot present the EEE area. The published FRM3 procedure is to read the whole D-Flash: 128 sectors, 32 KB (32768 bytes). Keep that file somewhere safe, and keep a second copy you will not overwrite.

The exact menu names differ by programmer. What this tool needs is the raw 32 KB D-Flash image, not a file that was already written as EEPROM.

## 2. Open the dump in the window

Start `dflash_to_eee.exe`, or `python3 gui.py` from a source checkout.

* Use **Browse...**, or **File → Open D-Flash...** (`Ctrl+O`).
* Or drop a `.bin` on the window if drag-and-drop is available.

The size line under the drop area should show **Size OK: 32768 bytes** for every built-in convertible profile. A short file is rejected. Extra bytes past 32 KB are a warning; they are ignored.

## 3. Pick the module profile

The **Vehicle / module** list defaults to **BMW / Mini - FRM3 footwell (supported)**. Change it to match the module you actually have:

* BMW / Mini FRM3 (E-series MC9S12XEQ384) → `bmw_frm3` (supported, 4 KB)
* Jaguar XF BCM / BCMB → `jlr_xf_bcm` (supported, 2 KB)
* F-series FRM listed as XET512 → `bmw_frm_f_xet512` (**experimental**)
* Jaguar / Land Rover KVM or RFA → `jlr_kvm` (**experimental**; unlock the chip before reading)
* BMW CAS4 / CAS4+ → conversion is disabled. This tool will not convert it.

Read the module panel: status badge, MCU, write-back notes, and (for experimental profiles) the assumptions. See [[Supported-Modules]] if you are unsure.

## 4. Convert and read the Validation panel

Click **Convert to EEPROM** (or `Ctrl+Enter`).

The **Validation** panel reports whether the conversion succeeded, whether there were warnings or errors, the image size, where the journal ended, and sector counts. For FRM3 it also prints VIN and part-number fields from the rebuilt image.

The **EEPROM preview** is a hex and ASCII view of the file you are about to program.

If the panel says records are outside this profile's EEE window, or that no image was produced, you likely picked the wrong size profile (2 KB vs 4 KB). The message will suggest a supported profile when one matches. See [[Troubleshooting]].

Do not save and write back an experimental or error-flagged image until you understand the warnings.

## 5. Save the EEPROM file

Click **Save EEPROM...** or **File → Save EEPROM...** (`Ctrl+S`). The suggested name is the dump name plus `_eee.bin`.

If the conversion reported errors, the window asks **Save this image anyway?** before it writes. The image may be wrong. Keep the original dump.

After a successful save, the window reminds you to write the file to the EEE partition, not to D-Flash, and to verify the read-back. It also shows the write-back notes for the profile you used.

Typical output sizes:

* FRM3 (and the experimental F-series profile): **4096 bytes**
* Jaguar XF BCM / BCMB (and the experimental KVM profile): **2048 bytes**

## 6. Write it back, then verify

On the programmer:

1. Set the partition the profile calls for (see the write-back notes and [[Supported-Modules]]). Setting a new partition **erases D-Flash**. That is why the original dump must already be backed up.
2. Program the converted file into the **EEE / EEPROM** area, not back into D-Flash.
3. Read the EEPROM back and compare it with the file you just wrote.

This tool does not clear fault memory, short-circuit counters, mileage, or checksums. After an FRM3 is back in the car, clear the fault memory. Reset short-circuit counters separately when the module needs that. Jaguar configuration and key programming can still require JLR SDD.

## Command line instead

```bash
python3 dflash_to_eee.py --profile jlr_xf_bcm dflash.bin eeprom.bin
```

The two-argument form is the original FRM3 command (`bmw_frm3`). See [[Command-Line]].
