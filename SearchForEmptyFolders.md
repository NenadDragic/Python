# Search for Empty Folders - SearchForEmptyFolders.py

This script prints the paths of all empty folders below a folder given on the command line.

## How it works

1. Requires exactly one argument - the folder to search - and otherwise prints a usage line and exits with code 1.
2. Checks that the path is a folder; if not, prints an error and returns.
3. Walks the folder tree with `os.walk`; a folder counts as empty when it contains neither files nor sub-folders.
4. Prints "Found empty folders:" followed by the paths, or "No empty folders found."

## Usage

```shell
python3 SearchForEmptyFolders.py /path/to/folder
```

No extra packages are needed.

## Notes

- Read-only: nothing is deleted or changed.
- A folder that only contains other empty folders is not reported itself - only the innermost empty ones are.
- [`FindEmptyFolders.py`](FindEmptyFolders.md) is the interactive variant that also prints the folder tree.
