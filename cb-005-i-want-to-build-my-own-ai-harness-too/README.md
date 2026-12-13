# I Want to Build My Own AI Harness, Too

*Ready-to-Run Files and Folders That Keep Claude Code Planned, Checked, and On Track*

The example code, practice data, and project files for this book by Casey Byron, chapter by chapter. Every example was run and tested with Python 3.12.

## What is in this folder

This book's files come in two parts:

- `codes/` — the code bundle (`cb-005-codes.zip`):
  - `chapter1.py` … `chapter20.py`: every example, chapter by chapter.
  - `files/chapterN/`: the `pocket-ledger` project at the end of each chapter, plus the practice files a chapter asks you to copy (such as `files/chapter7/practice/` and `files/chapter15/start/`).
  - `files/chapter20/weekly-report/`: the worked example of a harness for a different job.
  - `requirements.txt`: the packages, at tested versions.
- `kit/` — the kit download (`cb-005-kit.zip`):
  - `final/pocket-ledger/`: the finished project and its harness (end of Chapter 20).
  - `chapter02/` … `chapter20/`: the kit as it stands at the end of each chapter. Start a chapter from the previous chapter's folder, or compare the two to see what changed.
  - `README.md`: what each chapter added or changed.

## How to download

- **This book only:** open the repository's **Releases** page and download `cb-005-codes.zip` and `cb-005-kit.zip`.
- **Every book:** on the repository's main page, click **Code**, then **Download ZIP**, and open this book's folder.

Unzip into a plain folder in your home folder, not one that a cloud service syncs: a sync can copy a file while a program is writing it.

## Set up (once)

1. Install Python 3.12 or later (each book's Appendix A shows how).
2. Open a terminal in the `codes` folder and make a virtual environment:
   - Windows (PowerShell): `py -m venv .venv`, then `.venv\Scripts\Activate.ps1`
   - macOS and Linux: `python3 -m venv .venv`, then `source .venv/bin/activate`
3. Install the packages, at the versions the book was tested with:
   `python -m pip install -r requirements.txt`

## Run the chapter files

- `chapter1.py` … `chapter20.py` hold every example in the order it appears in the book.
- Run a whole file with `python chapter1.py`, or open it in VS Code and click **Run Cell** above a `# %%` line to run one example (Run Cell needs the Jupyter extension; without it, select the lines and press Shift+Enter).
- Each file moves into its own `files/chapterN/` folder before it runs, so the practice data is always found.
- Examples that stop with an error on purpose (the Read and Fix exercises) are commented out; remove the `#` signs to try them. Examples that use `input()` wait for you to type an answer.
- To run a chapter's project tests, open a terminal in `files/chapterN/pocket-ledger/`, with the virtual environment active, and run `python -m pytest`.

## Notes for this book

- **Use the kit for the project.** Copy one `pocket-ledger` folder to a plain folder in your home folder, make a virtual environment there, install its `requirements.txt`, and run `python -m pytest`. Then start Claude Code in that folder.
- **Turn on the gate** once per copy (Chapter 11): `git init` if the folder is not a Git project yet, then `git config core.hooksPath .githooks`.
- **macOS and Linux:** a copy from a ZIP download or a web upload may lose the gate's "run me" mark. Run `chmod +x .githooks/pre-commit` once. Without it, Git skips the gate and prints a hint that the hook "was ignored because it's not set as executable", and two tests in `harness/tests/test_gate.py` fail with "the gate did not run".
- **Hidden files.** Names that start with a dot (`.claude/`, `.githooks/`, `.gitignore`, `.mcp.json`) are part of the kit. Some file managers hide them; they are still there.
- **Chapter 20:** from the kit's `pocket-ledger` folder, `python harness/kit_init.py ../weekly-report` copies the harness into a new project and prints a to-do list.

## Safety

All data here is invented practice data. Keys and passwords are obvious fakes such as `YOUR_API_KEY_HERE`; never put a real one in these files.

## License

The code and practice data are under the MIT License (see `LICENSE` in the top folder of the repository). The book's text is not included.

