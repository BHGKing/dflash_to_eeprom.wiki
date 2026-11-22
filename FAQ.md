# Command line

The command-line tool is `dflash_to_eee.py`. It uses the same library as the desktop window.

```bash
python3 dflash_to_eee.py [options] <dflash> <eeprom>
```

If you installed the package, the same entry point is `dflash-to-eeprom`.

## Historical two-argument form

```bash
python3 dflash_to_eee.py dflash.bin eeprom.bin
```

When you pass exactly two arguments and neither starts with `-`, the tool behaves like the original 2017 FRM3 script:

* The profile is always `bmw_frm3`.
* Log lines and output bytes are kept compatible with the samples in `ci/`.
* A longer file is still replayed from its first 32 KB.
* There is no `--strict` handling in this form.

This is the command to use when you want the original FRM3 behaviour.

## Arguments

From the parser in `dflash_eee/cli.py`:

| Argument | Meaning |
| --- | --- |
| `--profile ID` | Module profile id. Default: `bmw_frm3` |
| `--list-profiles` | List built-in and drop-in profiles, then exit |
| `--strict` | Exit with status 2 when the dump size, layout, or records look wrong |
| `--version` | Print `dflash-to-eeprom` plus the version and exit |
| `dflash` | Input D-Flash dump |
| `eeprom` | Output EEPROM image to write |

Built-in profile ids: `bmw_frm3`, `jlr_xf_bcm`, `bmw_frm_f_xet512`, `jlr_kvm`, `bmw_cas4`. Drop-in JSON profiles use the `id` in the file. See [[Supported-Modules]] and [[Adding-a-Profile]].

## Examples

```bash
python3 dflash_to_eee.py --list-profiles
python3 dflash_to_eee.py --version
python3 dflash_to_eee.py --profile jlr_xf_bcm dflash.bin eeprom.bin
python3 dflash_to_eee.py --profile bmw_frm3 --strict dflash.bin eeprom.bin
```

`--list-profiles` prints each id, status label (Supported, Experimental, or Not supported), title, MCU, sizes or “Conversion disabled”, and any assumption text. If a drop-in file failed to load, a `Profile load error:` line is printed to stderr, and the command exits with status 1.

## Exit status

| Status | When |
| --- | --- |
| 0 | The image was written (or `--version` / a clean `--list-profiles`) |
| 1 | Bad usage, unknown profile, the file could not be read or written, the profile does not convert, the dump is too short, or no image was produced |
| 2 | Only with `--strict`: the length is not the profile's D-Flash size, or the journal looks wrong (errors, corrupt layout, or a size warning) |

If you omit the two file names (and you are not listing profiles or printing the version), usage is printed:

```
Usage: dflash_to_eee.py <dflash> <eeprom>
       dflash_to_eee.py --profile <id> <dflash> <eeprom>
```

An unsupported profile (`bmw_cas4`, or a drop-in with conversion disabled) prints the profile summary and write-back notes to stderr and exits 1. It does not write an output file.

Checks and field lines are also printed to stderr after a conversion that used `--profile` (or any form other than the two-argument historical command).

## From Python

```python
from dflash_eee import convert_bytes, get_profile

result = convert_bytes(open("dflash.bin", "rb").read(), get_profile("bmw_frm3"))
if result.ok:
    open("eeprom.bin", "wb").write(result.image)
```

`result.ok` is true only when an image was produced and there were no error-level issues.
