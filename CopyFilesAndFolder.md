# Copy Files and Folders by Extension - CopyFilesAndFolder.py

This script copies every file with a given extension from a source folder tree to a destination folder, keeps the sub-folder structure, and verifies each copy with a SHA-256 checksum.

## How it works

1. Creates the destination folder if it does not exist.
2. Walks the source folder (`os.walk`) and collects all files whose name ends with `extension_filter`.
3. For each file, shown on a `tqdm` progress bar:
   - works out the file's folder relative to the source and rebuilds it below the destination;
   - replaces `:`, `\` and `/` with `_` in the file name and in each folder name (one name at a time - never in the whole path), so names are valid on any target;
   - copies the file with `shutil.copy2` (timestamps are kept);
   - calculates SHA-256 of source and copy and prints "Copied and validated" or "Validation failed".
4. Errors for a single file are printed and the script continues with the next file.

## Usage

Edit the three variables at the bottom of the script, then run:

```shell
python3 CopyFilesAndFolder.py
```

Requires the `tqdm` package (`sudo apt install python3-tqdm` or `pip install tqdm`).

### Configuration (bottom of the script)

| Variable | Value | Meaning |
| --- | --- | --- |
| `source_folder` | `/run/user/1000/gvfs/smb-share:server=192.168.1.50,share=dragic/Daily` | Folder tree to copy from (here a GVFS-mounted SMB share) |
| `destination_folder` | `/home/nenad/Downloads/Temp` | Where the copies are placed |
| `extension_filter` | `.zipx` | Only files ending with this are copied |

## Notes

- Existing files at the destination are overwritten without asking.
- A failed checksum is only reported; the bad copy is not removed or retried.
- The extension match is case-sensitive (`.ZIPX` is not copied).
- Up to and including the previous version, the name clean-up was applied to the complete destination path, which turned `/home/nenad/Downloads/Temp/...` into a single folder called `_home_nenad_Downloads_Temp_...` in the current working directory. That is fixed: only individual file and folder names are cleaned now.
