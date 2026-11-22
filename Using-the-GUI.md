# Using the GUI

The desktop window is `gui.py`, packed as `dflash_to_eee.exe` on Windows. The window title is **D-Flash to EEPROM - free & open source**. A green bar at the bottom reads: *Free & open source (BSD-3) - the official download is free*.

A yellow banner at the top always shows the safety line: keep a backup of the original dump; write the new file to the EEE / EEPROM partition, not back to D-Flash, and read it back to verify; this tool does not clear fault memory, counters, or checksums.

## Starting it

* Windows: run `dflash_to_eee.exe`.
* From source: `python3 gui.py`. You can pass a dump path: `python3 gui.py dump.bin`.
* Python 3.10+ with Tk is required. Drag-and-drop needs `tkinterdnd2`. If it is missing, the drop area says to use Browse instead.

The default module is BMW / Mini FRM3.

## Menus and shortcuts

**File**

* **Open D-Flash...** (`Ctrl+O`)
* **Save EEPROM...** (`Ctrl+S`)
* **Quit**

**Help**

* **Verify this copy** — hash the running program; a tagged exe can also download the published checksum
* **Safety notes** — the safety banner text plus the write-back notes for the module you have selected
* **About** — version, the free-software notice, release tag and commit (or “running from source”), copyright, and a pointer to Verify this copy

`Ctrl+Enter` runs Convert. There is no separate Convert menu item; the button is on the D-Flash card.

There is no Language menu and no Compare tab in the current `master` branch.

## D-Flash dump card

The left-hand card is titled **D-Flash dump**.

* Drop a file on the box, or click **Browse...**. The open dialog accepts `*.bin`, `*.eep`, `*.dflash`, `*.dump`, or any file.
* If several files are dropped, the first one is used, and the status bar says so.
* The size line reports **Size OK** when the length matches the profile, a red error when the file is too short, or an amber warning when there are extra bytes (those extra bytes are ignored).
* **Convert to EEPROM** runs the replay. For a module marked not supported, the button reads **Conversion disabled** and cannot be clicked.
* **Save EEPROM...** stays disabled until a conversion produces an image.

## Vehicle / module card

The right-hand card is a drop-down of every built-in profile plus any drop-in JSON profiles that loaded. Labels come from each profile's menu text, for example:

* BMW / Mini - FRM3 footwell (supported)
* BMW - FRM F-series XET512 script (experimental)
* Jaguar - XF BCM / BCMB (supported)
* Jaguar / Land Rover - KVM / RFA (experimental)
* BMW - CAS4 / CAS4+ (not this tool)

A badge next to the list shows **Supported**, **Experimental**, or **Not supported**.

The text under the list shows, in order: that status, the MCU, the vehicles text, the summary, then (when conversion is enabled) D-Flash size, EEPROM image size, the partition line, and the record format (*S12XE EEE, sector header 0xFACF, 63 records of 4 bytes*). Then come **Write-back** notes, a **Why this is experimental** section when the profile has assumptions, and **Sources**. If a drop-in JSON file failed to load, **Drop-in profile problems** lists the errors.

Changing the module clears any previous image. The Validation panel then says *Profile changed. Convert again before saving.*

## Validation panel

After Convert, this panel is the place to decide whether to save. It is not a second conversion. Headlines you will see:

* **Conversion succeeded**
* **Converted with warnings**
* **Converted with errors - read them before saving**
* **Conversion failed** (no file is produced; Save stays disabled)

Typical lines under the headline:

* Wrong-size warnings
* Records outside this profile's EEE window, and a suggestion to try another profile when one matches
* How many sectors are not S12XE EEE records, or how many records have an unknown command code
* `EEPROM image: N bytes.`
* `Journal ends at sector N.` plus why (ready sectors, the half-full sector, or the longest erased run)
* `Sectors: V valid, C current, R ready, E erased, U unrecognized. Records applied: N.`
* For FRM3 only: VIN, production and programming dates, and part-number fields decoded from the rebuilt image

A full list of messages is on [[Troubleshooting]].

## EEPROM preview

This is a hex dump of the image you are about to program: offset, hex bytes, and ASCII. All `0xFF` in the preview means those words were never written by a journal record (erased EEPROM). If conversion failed, the pane says *No image was produced.*

## Saving

Save writes only the converted EEPROM image, never the original D-Flash dump.

The suggested file name is the dump's stem plus `_eee.bin` (or `eeprom.bin` if the dump path is unknown). If the result has errors or was marked corrupt, you must confirm **Save this image anyway?** first.

After a successful save, a dialog repeats: write it to the EEE partition, not to D-Flash, and verify the read-back, plus the profile's write-back notes.

## First-run notice and Verify this copy

The first time the app opens, a **Verify this copy** dialog appears. It does not use the network. It explains that the official copy is free, why SmartScreen warns, and (for a published exe) shows the SHA-256 of the file that is running. Buttons: **Open release page**, **Open source repository**, **Dismiss**.

**Help → Verify this copy** opens the same dialog and, when this is a tagged official exe, downloads `SHA256SUMS.txt` for that tag. Possible results: the file matches, it does not match, or it could not check (no tag, not an exe, the file could not be read, or the checksum could not be downloaded). See [[Installation]].
