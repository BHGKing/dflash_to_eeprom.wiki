# Adding a profile

Built-in profiles live in `dflash_eee/profiles.py` and are part of the project source. A shop can also drop a JSON file into a `profiles` folder without rebuilding the program.

The repository does not currently ship a `profiles/` folder. You create it yourself.

## Where to put the file

The program looks for `*.json` files in:

* a `profiles` directory next to the **working directory** (the folder you started the program from), and
* for the frozen Windows executable, a `profiles` directory **next to `dflash_to_eee.exe`**

Both locations are used if they exist. An id that collides with a profile already loaded (including a built-in id) is rejected for that file only; the other profiles still load. A bad JSON file is reported and skipped. In the window, load errors appear under **Drop-in profile problems**. On the command line they print as `Profile load error:` on stderr.

## Drop-in files are always experimental

A JSON profile is **never** treated as supported. If the file asks for `"status": "supported"`, it is loaded as experimental, and a note is added that it came from that file. Supported means the geometry was checked against the sources cited on a built-in entry.

`"status": "unsupported"` is allowed and disables conversion, the same way `bmw_cas4` does.

Experimental profiles must include assumption text. The loader also appends the drop-in note to the assumptions.

## JSON shape

Required keys: `id`, `title`, `manufacturer`, `status`, `mcu`, `vehicles`, `dflash_size`, `eee_size`, `summary`, `write_notes`, `sources`.

`id` must be a lowercase identifier: start with a letter, then letters, digits, or underscores (`shop_module` is fine; `Shop-Module` is not).

`sources` must be a non-empty list of strings.

Optional keys and defaults:

| Key | Default | Notes |
| --- | --- | --- |
| `menu_label` | the `title` | Text shown in the module list |
| `assumptions` | `""` | The loader always appends a sentence that the file is a drop-in, which satisfies the experimental-profile rule. You should still write what you have not verified. |
| `dfpart_sectors` | omitted | User D-Flash sectors |
| `erpart_pages` | omitted | EEE pages |
| `scan_sectors` | 128 | How many 256-byte sectors to read |
| `scan_offset` | 0 | Byte offset to start scanning |
| `partition_confirmed` | `false` | If true and conversion is on, `eee_size` must equal `erpart_pages * 256` |
| `unknown_sector` | `"error"` | `"error"` or `"warn"` for a sector whose header is not `0xFACF` or erased |
| `fields` | `[]` | Leave empty unless you have measured offsets on dumps from that module |
| `conversion_enabled` | true, unless status is unsupported | Forced off when status is unsupported |

`eee_size` must equal `erpart_pages * 256` when you mark the partition confirmed. The AN3490 size rule is checked: `(128 - DFPART) / ERPART` must be at least 8, and at least 12 EEE sectors are required when ERPART is 1. `ERPART` 0 is the documented “no EEE” partition and requires every sector to be user D-Flash (`DFPART` 128).

Do not add field offsets unless you have measured them on dumps from that module. The FRM3 VIN and part-number offsets are not a generic map.

## Example

This is the example from the project README:

```json
{
  "id": "shop_module",
  "title": "Shop module",
  "manufacturer": "BMW",
  "status": "experimental",
  "mcu": "MC9S12XEQ384",
  "vehicles": "Which cars, and how you identified the MCU.",
  "dflash_size": 32768,
  "eee_size": 2048,
  "dfpart_sectors": 0,
  "erpart_pages": 8,
  "summary": "What the dump is.",
  "write_notes": "What to program, and what not to.",
  "assumptions": "What you have not verified.",
  "sources": ["Where the sizes came from."]
}
```

After you save the file, restart the program (or rerun `--list-profiles`) and confirm the new id appears with status Experimental.

A built-in profile is only marked supported in source after the geometry has been checked and the assumption field is empty. If you have a module map worth adding to the project, open an issue or a pull request on [the repository](https://github.com/BHGKing/dflash_to_eeprom) rather than editing a JSON file and calling it supported.
