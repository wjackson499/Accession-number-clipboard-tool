# Accession Number Clipboard Tool – Instructions

## What It Does
This tool loads a list of accession numbers from a text file and steps
through them one at a time, automatically copying each number to your
clipboard so you can paste it directly into VistA.

---

## Setup

1. Make sure Python is installed on your computer.
2. Save the script file as **acc_clipboard.py** in a folder of your choice.
3. Prepare your accession number list as a plain text file (.txt),
   with numbers separated by spaces or on separate lines. Example:

       8660600253 8660601271 8660601307 8660601364

---

## How to Run

Double-click **acc_clipboard.py**, or open a command prompt and type:

    python acc_clipboard.py

---

## How to Use

1. Click **Load File** and select your accession number text file.
2. The first accession number will appear on screen and is automatically
   copied to your clipboard.
3. Switch to VistA and paste the number using **Ctrl+V**.
4. When ready for the next number, press the **Spacebar** or click
   the **Next →** button.
5. The next number is automatically copied to your clipboard.
6. Repeat steps 3–5 until all numbers are processed.
7. When finished, the tool will display **Done** and disable the Next button.

---

## Tips

- The tool window stays on top of VistA so you can always see it.
- The progress counter shows where you are in the list (e.g. "3 of 47").
- If you need to stop and address an issue in VistA, just take your time —
  the tool will not advance until you press Spacebar or click Next.
- You can reload a new file at any time by clicking **Load File** again.

---

## Troubleshooting

- **Window opens and closes instantly:** Run from the command prompt so
  you can see any error messages.
- **Numbers not copying:** Make sure the tool window has been opened and
  a file has been loaded before switching to VistA.
- **Wrong numbers in the file:** Open your .txt file in Notepad to verify
  the accession numbers are correct before loading.
