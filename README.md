# Flint

**A code editor for students who get stuck.** It shows the wrong line, helps you fix it, and explains why in simple words.

## [⬇ Download Flint for Windows](https://github.com/anshuman83-40/flint-app/releases/latest/download/Flint-Setup.exe)

Free. Windows 10 or 11. About 108 MB.

![Flint shows the wrong line and what went wrong](flint.png)

## Install

1. **Download it with Chrome if you can.** In our test on 27 December 2026, Chrome saved Flint without a warning.
2. **Using Microsoft Edge?** It stops the download and says the file **"could harm your device"**. Press **Ctrl+J** to see your downloads, then click **Keep**.

   ![Edge asks if you want to keep Flint-Setup.exe. Click Keep.](edge-keep.png)

3. Open **Flint-Setup.exe**. Windows may say **"Windows protected your PC"**. Click **More info**, then **Run anyway**.
4. Flint opens by itself. Click **Try an example** and press **F5**.

**Why the warnings?** Flint is new and not signed yet, so Microsoft doesn't know it. Only download Flint from this page.

**No "Run anyway" button?** Then your PC has **Smart App Control** turned on, or it belongs to a school or office. It only opens apps Microsoft knows, so Flint can't be installed there yet. Please don't turn your protection off for it.

## What it does

![A bracket is missing on line 11. Flint marks the place and offers to fix it](marks.png)

- **Marks mistakes while you type.** Forget a bracket or write `prnt`, and Flint shows the exact place, a few plain words and a **Fix** button. It waits until you stop typing. This works for Python and JavaScript.
- **Shows the wrong line** when your code stops with an error.
- **Fixes misspelled imports.** Type `import numpay` and it offers `numpy`.
- **Installs missing modules** with one button.
- **Ctrl+U opens AI help.** Ask "why is this wrong?" in English, Hindi or Hinglish. Or ask for just a hint.
- **Finds words in all your files** with **Ctrl+Shift+F**, and jumps to where a function was made with **F12**.
- **Opens files from File Explorer.** Drag a file onto Flint, or right-click it and pick **Open with > Flint**.
- **Keeps your unsaved work** if your computer turns off. **Ctrl+Shift+T** brings back a file you closed.
- **Menus in simple words**, like "Go to the error" and "Save a copy as". Help has all the keyboard shortcuts.
- **Two colour styles**, Navy and Black, and any text size, in the View menu.
- Runs Python, JavaScript, C, C++, Java and Go, if they are on your computer. If one is missing, Flint shows where to get it.

## AI help

AI help uses your own account, so nobody else can use up your limit.

- **Gemini:** press **Get a free key**, copy the key, then press **Paste my key**. Google says you must be 18 or older, and on the free plan Google can use what you send to improve its products. Don't send private code.
- **ChatGPT:** press **Continue with ChatGPT** and sign in.

The person button next to **Ask AI** shows what is connected. Sign out or change your key there.

**Never share your key with anyone.** It is like a password.

## Your privacy

Flint has no account and no tracking. Your code stays on your computer until you ask the AI something. Then the AI you picked gets your question, what your last run printed, and the files named in the question box. Press × next to a file your code uses to leave it out.

- Files like `.env` are never sent.
- Flint takes out the keys and passwords it recognises. It can't know them all, so check your code before you ask.
- Links in an AI answer show their real address before they open.
- Once a day Flint asks GitHub if there is a newer version. Nothing about you or your code is sent.

## Get a newer version

From version 1.2, Flint tells you at the bottom of the window when a newer one is ready. Download it again from the link above and open it. Your settings and files stay.

## Remove it

Windows Settings > Apps > Flint > Uninstall.

## Found a problem?

Write it in [Issues](https://github.com/anshuman83-40/flint-app/issues). A screenshot helps a lot. Hide your key first.

---

Flint is not made or approved by OpenAI, Google or Microsoft. It is built with other people's free work, listed in [licences.txt](licences.txt).
