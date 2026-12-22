# REVIEW-1222: mp3-to-m4b

Stopped early on 22 Dec 2026 at the owner's request. This is a saved state, not a finished review.

**How far to trust this:** everything under "Suspected" comes from one reading of the code. No second reader has tried to refute it and no fault was reproduced by running the script, unless a line says "run". Nothing was fixed; this branch holds only this file.

## Run
- `npx skills add geragarazagh/mp3-to-m4b -g`: run on Ubuntu 24.04, installed.
- `claude plugin marketplace add` and `claude plugin install mp3-to-m4b@mp3-to-m4b`: run, installed, version 0.2.2; `claude plugin validate` passed.
- `gemini extensions install`: inconclusive. It stopped at its own "Do you want to continue?" question; a piped "y" was not taken and nothing was installed. Try again in a real terminal.

## Suspected, not cross-checked (scripts/m4b.py on main 7438435)
1. The cover is converted only after the whole book is encoded (lines 322-332, `check=True`). An empty or broken cover.jpg, or a wrong `--cover` path, would end in a traceback after minutes of work, with no book.
2. The final file is written straight to its name (line 337). If that step fails, for example on a full disk, a partial .m4b stays there; with `--overwrite` the old book is already gone.
3. `PART+SECONDS` is not checked against the length of the last part (line 304). For one long file with several chapters, a time past the end would give a chapter that starts after it ends.
4. The decoders inherit standard input (line 283, no `-nostdin`), so a shell loop that feeds folder names can lose lines; the converter skill names this mistake itself.
5. `clean_title` strips anything like ".10" at the end of tag titles as if it were a file extension (line 68): "Chapter 1.10" becomes "Chapter 1".
6. `clean_title` strips leading numbers even in ordinals (line 70): "10th Kingdom" becomes "th Kingdom", "1-я глава" becomes "я глава".
7. An empty chapters file: IndexError in `read_chapters` (line 175).
8. If the assistant's tool stops the script on a timeout (SIGTERM), the working folder `m4b-...` stays beside the book.
9. Windows with a Cyrillic code page: the same decoding crash as in converter's av.py.
10. A relative folder name such as `Dune: Part One` would be read by ffmpeg as a protocol.

## Not begun
Building any book, long and large files, the manual ffmpeg way of SKILL.md, separate passes, cross-checks, fixes.

## Read
README.md, SKILL.md, scripts/m4b.py, the manifests. Not read: icons, LICENSE, the branch `directory`.
