# Releasing

This page is for maintainers of [BHGKing/dflash_to_eeprom](https://github.com/BHGKing/dflash_to_eeprom). Techs who only need a copy of the exe should use the [Releases page](https://github.com/BHGKing/dflash_to_eeprom/releases) and [[Installation]].

## What a version tag does

Pushing a version tag runs `.github/workflows/release.yml`. That workflow:

1. Checks out the tag
2. Runs the tests (`python -m pytest -q`)
3. Writes the tag and commit into `dflash_eee/build_info.py` so the exe knows which release it is
4. Builds `dflash_to_eee.exe` with `dflash_to_eee.spec` (PyInstaller, on `windows-latest`, Python 3.12)
5. Writes `SHA256SUMS.txt` (lowercase SHA-256, two spaces, then `dflash_to_eee.exe`)
6. Publishes a GitHub Release for the tag, attaching the exe and the checksum file

The release notes open with a **This software is free** callout, then a **Verify your download** section (why SmartScreen warns, the SHA-256, the PowerShell command, the source tag and commit, and the Actions run that built the exe), and then the notes GitHub generates from commits since the previous tag.

Authentication is the built-in `GITHUB_TOKEN` with `contents: write`. No other secret is required. The exe is unsigned.

## Tag and push

From an up-to-date `master`:

```bash
git checkout master
git pull origin master
git tag -a v1.0.0 -m "v1.0.0"
git push origin v1.0.0
```

Tags must look like `v1.0.0` (a `v`, then three numeric parts). A suffix such as `v1.0.0-rc.1` is allowed and is published as a **pre-release**. The workflow refuses any other tag shape.

The release shows up on the repository Releases page when the workflow finishes. Check the download before you run it. The steps are under [[Installation]].

## Drafting the release in the GitHub UI

Creating the release in the GitHub UI does the same work. Open **Releases → Draft a new release**, choose or create the tag on `master`, generate the notes if you want them filled in now, and publish. Publishing creates the tag, which starts the workflow and attaches the exe and checksum to that release. A draft stays a draft; the files are added when the build finishes, and you publish it yourself.

## Rebuild an existing tag

To rebuild a tag that already exists, open **Actions → Release → Run workflow** and enter that tag. The new exe and checksum replace the previous files (`--clobber`). The notes are rewritten the same way, so the SHA-256 in the verify section matches the file that was just built.

## Other automation

`.github/workflows/ci.yml` runs on every push and pull request: tests on Ubuntu, and a Windows exe build uploaded as the artifact `dflash-to-eee-windows`. That artifact is a CI build, not a tagged release, and it does not include `SHA256SUMS.txt`.
