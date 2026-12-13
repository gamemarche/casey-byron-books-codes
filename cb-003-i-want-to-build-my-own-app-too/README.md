# I Want to Build My Own App, Too

*Turn Your Python Tools into Small Web Apps with Claude*

The example code, practice data, and project files for this book by Casey Byron, chapter by chapter. Every example was run and tested with Python 3.12.

## What is in this folder

- `codes/` — the code bundle:
  - `chapter1.py` … `chapter20.py`: every example, chapter by chapter.
  - `files/chapter1/` … `files/chapter20/`: the app as it stands at the end of each chapter, with its practice data and tests.
  - `files/chapter20/`: the finished studio app (see its own `README.md`).
  - `requirements.txt`: the packages, at tested versions.

## How to download

- **This book only:** open the repository's **Releases** page and download `cb-003-codes.zip`.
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
- To run a chapter's project or its tests, open a terminal in `files/chapterN/` (or the project folder inside it), with the virtual environment active, and run `python -m pytest`.

## Notes for this book

- **Start an app** from its chapter folder with `streamlit run app.py` (in Chapter 1, `streamlit run hello_studio.py`). Your browser opens it; press Ctrl+C in the terminal to stop it.
- **Practice data changes.** The examples in Chapters 4, 13, and 17 write to their practice data, so a second run in the same folder gives different results. In Chapter 13, `copy_to_sqlite.py` stops with an error that the table already exists if `studio.db` is already there; that is on purpose, so it never overwrites your data. To start a chapter again from the beginning, unzip a fresh copy of its folder.
- **Chapter 20:** in `files/chapter20/`, run `python check_studio.py`, then `python start_studio.py`. Run `python -m pytest` before you change anything.

## Safety

All data here is invented practice data. Keys and passwords are obvious fakes such as `YOUR_API_KEY_HERE`; never put a real one in these files.

## License

The code and practice data are under the MIT License (see `LICENSE` in the top folder of the repository). The book's text is not included.

