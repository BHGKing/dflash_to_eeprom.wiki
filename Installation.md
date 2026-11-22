# Installation

The usual way to run the tool on Windows is the official single-file executable, `dflash_to_eee.exe`, from the Releases page. You can also run it from source on Windows, macOS, or Linux.

## Download the official exe

1. Open the official releases page: [https://github.com/BHGKing/dflash_to_eeprom/releases](https://github.com/BHGKing/dflash_to_eeprom/releases)
2. Open the latest release (or the tag named in the notes you want).
3. Download both of these from the **same** release:
   * `dflash_to_eee.exe`
   * `SHA256SUMS.txt`

The official version is free. If someone charged you for a copy, get the official one from that page instead. See [[License-and-Credits]].

The file is **not code-signed**. That is expected. The release workflow builds it on GitHub Actions and attaches it to the tag. It does not add a publisher signature.

A CI run on every push and pull request also builds an unsigned Windows exe and uploads it as a workflow artifact named `dflash-to-eee-windows`. That CI build does not embed a release tag and does not include `SHA256SUMS.txt`. Prefer the file on the Releases page.

## “Windows protected your PC”

The first time you open `dflash_to_eee.exe`, Windows SmartScreen may show **Windows protected your PC**. That is the dialog Windows uses for an unsigned program downloaded from the internet. It does not mean the file failed a checksum check.

Click **More info**, then **Run anyway**, only after the hash matches (next section). If you would rather not run the downloaded exe, [build it from the same tag](#build-from-source).

## Verify the SHA-256

`SHA256SUMS.txt` contains a lowercase SHA-256, two spaces, then `dflash_to_eee.exe`. The release notes print the same hash, and they link the tag, the commit, and the Actions run that built the exe. If the hashes differ, do not run the file.

In PowerShell, in the folder where you saved the exe:

```powershell
Get-FileHash .\dflash_to_eee.exe -Algorithm SHA256
```

`certutil` prints the same hash:

```bat
certutil -hashfile dflash_to_eee.exe SHA256
```

Compare that value with the line in `SHA256SUMS.txt` and with the SHA-256 in the release notes. Letter case does not matter.

### Help → Verify this copy

Once the program is running, **Help → Verify this copy** computes the SHA-256 of the exe that is actually running.

* If the exe was built by the release workflow (a version tag is embedded) and GitHub can be reached, the program downloads `SHA256SUMS.txt` for that tag and reports **match**, **mismatch**, or that it **could not check**.
* The download times out after a few seconds.
* Starting the program does **not** contact the network. The online check happens only when you choose **Verify this copy**.
* A source checkout says it is running from source instead of hashing the Python interpreter. There is no published exe hash to compare in that case.

The first time the program starts, it shows a one-time notice with the free-software message, the SmartScreen explanation, and (for a published exe) the SHA-256 of the file that is running. The dialog has buttons to open the release page or the source repository. Dismissing it records the flag in `%APPDATA%\dflash_to_eee\config.json` on Windows, so the notice is not shown again. On other systems the same file lives under `$XDG_CONFIG_HOME/dflash_to_eee/` or `~/.config/dflash_to_eee/`.

## Run from source

You need **Python 3.10 or newer**, with Tk (the `python3-tk` package on Debian/Ubuntu). Drag-and-drop in the window also needs `tkinterdnd2`. Browse works without it.

Check out the tag named in the release notes if you want to match a published build. The example below uses `v1.0.0`; use the tag you actually downloaded.

```bash
git clone https://github.com/BHGKing/dflash_to_eeprom.git
cd dflash_to_eeprom
git checkout v1.0.0
python3 -m pip install -r requirements.txt
python3 gui.py
```

You can also start the window with a dump already chosen:

```bash
python3 gui.py dump.bin
```

The command-line tool is:

```bash
python3 dflash_to_eee.py --list-profiles
python3 dflash_to_eee.py dflash.bin eeprom.bin
```

See [[Command-Line]] and [[Using-the-GUI]].

If you install the package (`pyproject.toml` names it `dflash-to-eeprom`, version 2.0.0 in the source tree), the entry points are `dflash-to-eeprom` and `dflash-to-eeprom-gui`.

### Build your own Windows exe

On Windows, with Python 3.10 or newer, `build.cmd` in the checkout installs PyInstaller and tkinterdnd2 and writes `dist\dflash_to_eee.exe` from `dflash_to_eee.spec`. A local build has no publisher signature either, and it has no release tag embedded, so **Help → Verify this copy** cannot pick a published checksum automatically. You produced the file from the source you checked out.

## Drop-in profiles

You can add a `profiles` folder of JSON files next to the working directory, or next to the frozen exe. Those files always load as experimental. See [[Adding-a-Profile]].

## Tests (optional)

From a source checkout:

```bash
python3 -m pytest -q
```
