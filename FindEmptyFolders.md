# Find Empty Folders (with Tree) - FindEmptyFolders.py

This script asks for a root folder, lists every empty folder below it, and then prints the whole folder structure as a tree.

## How it works

1. Prompts for the root folder and stops with a message if it does not exist.
2. Walks the folder tree with `os.walk`; a folder counts as empty when it contains neither files nor sub-folders.
3. Prints the number of empty folders and their paths, or "No empty folders found."
4. Prints the complete structure (folders and files, sorted by name) as an indented tree.

## Usage

```shell
python3 FindEmptyFolders.py
```

Then type or paste the folder path at the prompt. No extra packages are needed.

## Notes

- Read-only: nothing is deleted or changed.
- A folder that only contains other empty folders is not reported itself - only the innermost empty ones are.
- The tree lists every file, so the output is long for large folders. Every entry is drawn with `├──`, also the last one in a folder.
- [`SearchForEmptyFolders.py`](SearchForEmptyFolders.md) is the shorter variant that takes the path as an argument and prints no tree.
