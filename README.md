# ArchiveAtlas

Like cURL Craft, but for archives (tar, zip and 7z), and still offline. The HTML file is all that you need.

Pick a task, choose your options, and get a ready-to-run command that updates as you go. Nothing is sent anywhere: the page makes no network requests.

Commands covered:
- tar: make an archive (gzip, bzip2, xz, zstd, or chosen from the file name), extract (into a folder, only some files, drop leading folders, what to do with files that already exist), and list.
- zip: create, update, refresh or remove files, compression level, leaving files out, password, splitting, testing and moving.
- unzip: extract (into a folder, only some files, overwrite rules), list, detailed list and test.
- 7-Zip (7z, 7zz or 7za): make archives in 7z, zip, tar, gzip, bzip2 or xz format with compression level, password (and hidden file names), AES-256 for zip, split volumes, exclusions and delete-after; extract (keep folders or flatten, overwrite rules); list, technical list and test.

Beyond the options themselves:

- Explanation panel: it breaks the command into parts and says what each one does.

- Quick-start recipes: 18 examples such as a .tar.gz backup, a small .tar.xz that skips junk, extracting and dropping the top folder, zipping a folder without node_modules and .git, a password zip, a 7z that hides file names, an AES-256 zip, splitting into 100 MB pieces and checking an archive for damage.

- Shell and syntax choices: bash/zsh, PowerShell or cmd, with the right quoting, and short or long flags where the program has them (unzip and 7z don't, so they stay the same).

- Warnings: file name endings that don't match the compression, a folder that must exist before tar extracts into it, zip's weak password protection, original files deleted by zip -m and 7z -sdel, gzip/bzip2/xz holding only one file, passwords on types that can't have them, names that start with a dash, the zip quirk with -j and leave-out patterns, GNU-only tar options, and extracting into the current folder when you didn't choose one.

<img width="770" height="834" alt="aa2" src="https://github.com/user-attachments/assets/2d90f4c2-2b24-4a96-9a87-130239f644c6" />

Passwords are never typed into the page: the commands use the programs' own prompts (-e for zip, -p for 7z), so the password stays out of your shell history.

I ran the generated commands against real tar, zip, unzip and 7-Zip in short and long form, including file names with spaces, and they work. Two things I couldn't test: the macOS and Windows tar (bsdtar), and the commands in PowerShell or cmd.

Less common options (gzip, bzip2 and xz on their own, tar append and diff, multi-volume tar, advanced 7z methods and filters) are left out. Use the "Extra options" box, or see `man tar`, `man zip` and `7z --help`.

Just open `ArchiveAtlas.html` in any browser. It works with no internet connection.
