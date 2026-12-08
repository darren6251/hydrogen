# Hydrogen

A fast, native, offline-first study workspace for macOS. Your notes and academic schedule live right on your Mac as plain Markdown files.

> **Latest version:** v3.0.0 · **Platform:** macOS (Apple Silicon / Universal)  
> **[Download the latest release](https://github.com/darren6251/hydrogen/releases/latest)**  
> *Upgrading from darNotes v2? Hydrogen v3 is a seamless in-place upgrade—your existing notes, subjects, backups, and `darnotes://` links carry over automatically.*

**Built for macOS, light on your battery:** low CPU and memory use, built with Apple’s native frameworks (`SwiftUI`, `AppKit`, `PDFKit`, `Vision`, `JavaScriptCore`, `UserNotifications`), and 100% usable offline. The internet is only used for optional extras like cloud AI, one-click standalone Python, and update checks.

---

## What’s New in Hydrogen v3.0.0

- **Academic Schedule Calendar & Tasks (`Schedule.md`):** Interactive month calendar, priority tasks with completion progress ring, a **Next Up** hero notice on your Home page, one-click `.ics` university timetable import, **10:30 PM night-before macOS notifications**, and offline natural-language quick-add (e.g., `CS2040 Lecture tomorrow 14:00-16:00 @ LT19`).
- **Agentic Hydrogen AI with Live Tools:** Hydrogen AI can now read and edit your calendar and tasks, search across lectures and practice sets to map concepts, safely organize notes into subjects/folders/pins (**never touches note body text**), and verify answers deterministically—working in **Local (`mlx_lm.server`)**, **Cloud (Groq)**, and **Copy & Paste** (ChatGPT, Gemini, Claude) modes.
- **Inline Code & Math Runner:** Run ```` ```python ```` and ```` ```js ```` / ```` ```calc ```` blocks directly inside your notes offline. Every Mac works out of the box via built-in `JavaScriptCore`, with auto-detection of existing Python or a 1-click ~18 MB standalone CPython download (no Terminal, no 700 MB Xcode Command Line Tools popup).
- **PDF & Word (`.docx`) Import + Export:** Drag and drop `.pdf` slides (with on-device `Vision` OCR for scanned pages) or `.docx` files straight onto any subject notebook to convert them into searchable Markdown notes—and export any note or Subject Cheat Sheet directly to **PDF** or **Word (`.docx`)**.
- **Contextual Feature Tips:** Non-intrusive native macOS popovers appear next to controls the first time you use them (replay anytime via `?` or **Help ▸ Show Feature Tips Again**).

[Full v3.0.0 release notes →](https://github.com/darren6251/hydrogen/releases/latest)
## Why "Hydrogen" (and what happened to darNotes)?

**darNotes** started as a quick personal notebook I named after myself in about five seconds. Then it accidentally grew an academic calendar, offline OCR, an agentic AI with live tools, and a built-in Python runner—at which point calling it "darNotes" felt like naming a spaceship "Darren’s Bicycle." 

"cannot, no no no, need to be better and more W"

So welcome to **Hydrogen** (element #1):
- **Lightest element in the universe** — just like this app on your Mac’s CPU, RAM, and battery. 
- **Simple on the outside, ridiculously high energy inside** — plain Markdown files on disk, serious study power when you need it.
- **Zero painful migration** — your existing darNotes folder, notes, subjects, backups, and `darnotes://` links all carry over automatically.

---

## Features

### Academic Schedule & Tasks
- **Two-Way `Schedule.md` Sync:** Your calendar is stored in human-readable Markdown right inside your notebook folder:
  ```markdown
  # Schedule

  ## 2026-12
  - 2026-12-09 | 14:00-16:00 | CS2040 Lecture | LT19
  - 2026-12-10 | All day | Final Project Submission | Canvas
  - 2026-12-12 | 09:30-11:00 | Dentist Appointment
  ```
- **Home Page Spotlight:** A clean **Next Up** banner at the top of your Library shows your next class, room, and tasks due today at a glance.
- **Smart Offline Quick-Add & `.ics` Import:** Type natural-language events/tasks offline (powered by macOS `NSDataDetector`) or import your university `.ics` timetable in one click.
- **10:30 PM Night-Before Reminders:** Optional native macOS notifications the evening before any day with classes or deadlines—zero background polling.
  

### Organized for Studying
- **Subject Library:** Group notes by course/subject, automatically structured into **Lectures**, **Tutorials**, **Practice**, and **Other**, plus custom subfolders.
- **Browser-Style Note Tabs:** Open multiple notes in tabs (`⌘1`–`⌘9`, `⌘T`, `⌘W`), each remembering its own view mode and scroll position.
- **Side by Side (`⌘\`):** Keep a reference note open beside the one you’re writing, flip sides, or swap which one you edit.

<img width="350" alt="First screenshot" src="https://github.com/user-attachments/assets/46ae2733-ab3c-4363-8488-2b85d5a0edf8" />
<img width="350" alt="Second screenshot" src="https://github.com/user-attachments/assets/0995ed69-583e-42bf-bdaf-3d2c5ab2715f" />

### Flexible Markdown Editor & Document Workflow
- **Three Modes:**
  - **Edit (`⌥⌘1`):** Clean, formatted Google Docs–style writing with inline tables, checkboxes, and hidden Markdown syntax.
  - **Split (`⌥⌘2`):** Side-by-side raw Markdown and live preview with linked scrolling, draggable reading line, and word selection mirroring.
  - **Preview (`⌥⌘3`):** Distraction-free reading with native text selection, macOS Look Up / Translate, and one-click highlighting.
- **Rich Study Syntax:** LaTeX math (`$...$` and `$$...$$`), runnable Python/JS code blocks, callouts (`> [!formula]`, `> [!exam]`, collapsible toggles), resizable tables, images, and 5 highlight colors.
- **Import & Export:** Drag `.pdf` (with automatic `Vision` OCR on scanned pages) or `.docx` files onto any subject notebook; export notes or Subject Cheat Sheets as **Markdown (`.md`)**, **PDF (`.pdf`)**, or **Word (`.docx`)**.
- **Safety & History:** Automatic daily backups, earlier version snapshots (`↩ Back`), and two-way sync with any local or cloud-synced folder (iCloud Drive, Google Drive, Dropbox).
<img width="400" alt="Screenshot 2026-12-01 at 6 21 38 PM" src="https://github.com/user-attachments/assets/1f3cfdc8-a5ed-47f2-b0e5-2bb5d09588cd" />
<img width="400" alt="Screenshot 2026-12-01 at 6 21 21 PM" src="https://github.com/user-attachments/assets/42481375-8ce9-4d36-9b0b-43a82a8bf555" />
<img width="575" height="216" alt="Screenshot 2026-12-01 at 6 23 43 PM" src="https://github.com/user-attachments/assets/0eacb58c-b334-4c6c-ab34-be9c7dde2591" />

### Agentic Hydrogen AI & Study Tools
- **Live In-App Tools:** Let Hydrogen AI plan your week in `Schedule.md`, manage tasks, find which lecture or practice set covers a concept, organize note folders/subjects safely (metadata-only, never alters note text), and verify math/code deterministically with offline Python or `JavaScriptCore`.
- **Works With Any Setup:** Run against a local model (`mlx_lm.server`), Groq Cloud, or **Copy & Paste mode** (zero API key—paste replies from ChatGPT, Gemini, or Claude and Hydrogen executes `<tool_call>` actions locally).
- **Local Grammar Check:** Right-click any selection to proofread grammar and spelling using your local model.
- **Cheat Sheets & Reading Practice:** Auto-collect formula/exam callouts and `$$` blocks across a subject into an exportable cheat sheet, use side-by-side Reading Practice mode, and stay focused with the built-in Pomodoro timer, study streak, and exam countdowns.

<img width="400" alt="Reading Practice Mode" src="https://github.com/user-attachments/assets/2f3477af-1da0-4b53-a67b-2f1a486807a0" />
<img width="400" alt="Study Dashboard" src="https://github.com/user-attachments/assets/f2e7fb7e-30f0-4774-b08a-ceb43addabfb" />

### Extras
- Focus mode (`⇧⌘F`), custom background wallpapers (with quick peek `⇧⌘B`), Light & Dark themes, optional menu-bar companion dog, and built-in GitHub Release updates.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘0` / `⌥⌘0` | Library / Schedule & Tasks |
| `⌘N` / `⌘T` | New note / New note tab |
| `⇧⌘I` | Import PDF or Word (`.docx`) |
| `⇧⌘E` | Export note as Markdown |
| `⌘1` … `⌘9` | Go to tab 1–8 / last tab |
| `⌥⌘→` / `⌥⌘←` | Next / previous tab |
| `⌘W` / `⌥⇧⌘T` | Close tab / Reopen closed tab |
| `⌘\` / `⇧⌘\` | Show a tab beside / flip sides |
| `⌥⌘1` / `⌥⌘2` / `⌥⌘3` | Edit / Split / Preview |
| `⌘O` / `⌘P` | Quick switcher / Command palette |
| `⌘K` | Search all notes |
| `⌃⌘S` / `⇧⌘A` | Toggle sidebar / Hydrogen AI |

---

## Installation

1. Go to **[Releases](https://github.com/darren6251/hydrogen/releases/latest)** and download the latest `.zip` file.
2. Unzip and drag **Hydrogen.app** into your **Applications** folder.
3. On first launch, if macOS shows an unidentified developer warning, right-click **Hydrogen.app** → **Open** (or allow it in **System Settings → Privacy & Security**).
     <img width="746" height="320" alt="Screenshot 2026-12-01 at 6 17 36 PM" src="https://github.com/user-attachments/assets/38df2f72-35b0-483a-a7ef-9613ba39a84a" />
4. Pick a folder to store your notebook (or pick your existing darNotes folder), and you’re ready to go.

Already installed? Use **Hydrogen ▸ Check for Updates…** to update in place.

---

## License & Contact

All Rights Reserved. This repository distributes compiled releases only; the source code is closed source.

Built by **Darren Ng (yuma たなか)**. Found a bug or have a feature request?  
- Email: **darrenng@3-shot.com**  
- GitHub: **[github.com/darren6251/hydrogen](https://github.com/darren6251/hydrogen)**  
- LinkedIn: **[hk.linkedin.com/in/darren6251](https://hk.linkedin.com/in/darren6251)**
