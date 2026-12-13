# I Want to Automate My Work, Too

*Use Python and Claude to Handle Spreadsheets, Documents, Email, and Routine Tasks*

The example code, practice data, and project files for this book by Casey Byron, chapter by chapter. Every example was run and tested with Python 3.12.

## What is in this folder

- `codes/` — the code bundle:
  - `chapter1.py` … `chapter20.py`: every example, chapter by chapter.
  - `files/chapter1/` … `files/chapter20/`: the workbooks, documents, scripts, and tests each chapter uses.
  - `files/chapter20/month-end-helper/`: the finished project (see its own `README.md`).
  - `requirements.txt`: the packages for the later chapters, at tested versions.

## How to download

- **This book only:** open the repository's **Releases** page and download `cb-002-codes.zip`.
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

- **Email (Chapters 12 and 20)** goes to a practice mail service on your own computer, never to the internet. Start it first in a second terminal, in that chapter's folder, with `python practice_mail.py`, as the chapter shows.
- **Chapter 13:** `files/chapter13/data/` already holds a saved copy of the price index, so the report works without the practice server. The first time you run `fetch_index.py`, it says `Using saved copy …` instead of the book's `Saved …`. Delete `data/price-index-2026-10.csv` and start `index_server.py` to see the download step as the book shows it.
- **Chapter 20:** in `files/chapter20/month-end-helper/`, run `python -m month_end_helper --dry-run` first: it checks the workbooks in `inbox/` and lists each step it would take, without taking any.

## Safety

All data here is invented practice data. Keys and passwords are obvious fakes such as `YOUR_API_KEY_HERE`; never put a real one in these files.

## License

The code and practice data are under the MIT License (see `LICENSE` in the top folder of the repository). The book's text is not included.

