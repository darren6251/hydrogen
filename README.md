# <img width="104" height="36" alt="Screenshot 2026-12-10 at 7 09 31 PM" src="https://github.com/user-attachments/assets/64c48b80-5a1e-4ffb-869c-b35fafbc6b1a" /> Hydrogen 

A fast, native, offline-first study workspace for macOS. Your notes and academic schedule live right on your Mac as plain Markdown files.

> **Latest version:** v3.3.0 · **Platform:** macOS (Apple Silicon / Universal)
> **[Download the latest release](https://github.com/darren6251/hydrogen/releases/latest)**
>
> *Upgrading from darNotes v2 or Hydrogen v3.0? Hydrogen v3.3 is a seamless in-place upgrade: your existing notes, subjects, `Schedule.md`, backups, and `darnotes://` links carry over automatically.*

**Built for macOS, light on your battery:** low CPU and memory use, built with Apple’s native frameworks (`SwiftUI`, `AppKit`, `PDFKit`, `Vision`, `JavaScriptCore`, `UserNotifications`), and 100% usable offline. The internet is only used for optional extras like cloud AI, one-click standalone Python, and update checks.

---

## What’s New in Hydrogen v3.3.0

- **Living Study Desk (Home):** A calm, habit-driven home screen featuring **Pick up where you stopped** (with the exact sentence at your cursor + one-click **Resume · 25 min focus**), **Next Up** exam/class countdowns linked to real subjects, **Today’s Loop** micro-goals, a **Momentum** focus ring & 14-day chart, and ruled-paper **Subject Notebooks** with Fresh/Cooling/Cold recency states and weekly study goals.
- **Sidebar-Free Workspace & Drag-to-Split Dual Panes:** Removed the legacy sidebar in favor of a clickable **same-subject breadcrumb**, an upgraded Quick Switcher (`⌘K` / `⌘O` with `#Tags`, `Pinned`, `Trash`, and `Commands`), and **drag-to-split** side-by-side notes with resizable panes, outline jump, highlighting, in-place editing, and **Both-notes AI scope**.
- **Complete Snapshot Backups (`Backups & Restore`):** LZFSE-compressed snapshots every 5 minutes while you work, capturing notes, trash, subjects, schedule, tasks, scores and the activity log (and keeping every picture they use). Supports exact full restores (with an automatic **"Before restore"** undo snapshot) and single-note recovery.
- **Rock-Solid Multi-Mac Folder Sync:** Deleted notes, subjects and tasks stay deleted (no more zombies), files stay where you place them, renames wait until you pause typing, and edit conflicts are preserved in version history.
- **Statistics:** A full Study Statistics tab with study time per day by subject, a 16-week activity heatmap, weekly goal progress, and practice scores next to the time invested.
- **Context-Aware Hydrogen AI & Unified Settings:** 3 adaptive action chips + a `More ▾` menu tailored to your current screen or note type, plus a unified macOS-style Settings window (`General`, `Appearance`, `AI`, `Sync`, `About`).

[Full v3.3.0 release notes →](https://github.com/darren6251/hydrogen/releases/latest)

## Why "Hydrogen" (and what happened to darNotes)?

**darNotes** started as a quick personal notebook I named after myself in about five seconds. Then it accidentally grew an academic calendar, offline OCR, an agentic AI with live tools, and a built-in Python runner, at which point calling it "darNotes" felt like naming a spaceship "Darren’s Bicycle."

> "cannot, no no no, need to be better and more W"

So welcome to **Hydrogen** (element #1):

- **Lightest element in the universe:** just like this app on your Mac’s CPU, RAM, and battery.
- **Simple on the outside, ridiculously high energy inside:** plain Markdown files on disk, serious study power when you need it.
- **Zero painful migration:** your existing darNotes folder, notes, subjects, backups, and `darnotes://` links all carry over automatically.

**LOW CPU USAGE:**
<img width="977" height="84" alt="Screenshot 2026-12-12 at 3 15 31 PM" src="https://github.com/user-attachments/assets/db9f8555-8abe-4c74-a65a-0cee61f14869" />


**LOW RAM USAGE:**

<img width="649" height="115" alt="Screenshot 2026-12-12 at 3 16 51 PM" src="https://github.com/user-attachments/assets/ab9c8a0c-5de1-40b8-8853-2f8e7ae8cc08" />

---

## Features

### Living Study Desk & Academic Schedule

- **Two-Way `Schedule.md` Sync:** Your calendar (classes, exams and deadlines) is stored in human-readable Markdown right inside your notebook folder:

  ```markdown
  # Schedule

  ## 2026-12
  - 2026-12-09 | 14:00-16:00 | CS2040 Lecture | LT19
  - 2026-12-10 | All day | Final Project Submission | Canvas
  - 2026-12-12 | 09:30-11:00 | Dentist Appointment
  ```

- **Study Desk Overview:** See your **Next Up** exam or class countdown, **Pick up where you stopped** with a one-click Pomodoro resume, **Today’s Loop** tasks with course-code auto-tagging, the **Momentum** daily focus goal ring, and your **Where you left off** activity log.
- **Smart Offline Quick-Add & `.ics` Import:** Type natural-language events and tasks offline (powered by macOS `NSDataDetector`) or import your university `.ics` timetable in one click.
- **10:30 PM Night-Before Reminders:** Optional native macOS notifications the evening before any day with classes or deadlines, with zero background polling.

### Organized for Studying

- **Active Subject Notebooks:** Group notes by course/subject, structured into **Lectures**, **Tutorials**, **Practice**, and **Other**, plus custom subfolders, with weekly study-hour goals, practice score trends, exam/due badges, and Fresh/Cooling/Cold recency indicators.
- **Browser-Style Note Tabs & Same-Subject Breadcrumb:** Open multiple notes in tabs (`⌘1`–`⌘9`, `⌘T`, `⌘W`) that remember their own view mode and scroll position, or switch between sibling notes in the current subject directly from the editor header.
- **Drag-to-Split Dual Panes (`⌘\`):** Drag any tab or recent note onto the left or right half of the editor (or the **Split Study** drop zone) to compare two notes side by side with a resizable divider, heading outline jump, highlighting, in-place editing, and flip sides.

### Flexible Markdown Editor & Document Workflow

- **Three Modes:**
  - **Edit (`⌥⌘1`):** Clean, formatted Google Docs–style writing with inline tables, checkboxes, and hidden Markdown syntax.
  - **Split (`⌥⌘2`):** Side-by-side raw Markdown and live preview with linked scrolling, a draggable reading line, and word selection mirroring.
  - **Preview (`⌥⌘3`):** Distraction-free reading (the formatting bar auto-hides) with native text selection, macOS Look Up / Translate, and one-click highlighting.
- **Rich Study Syntax:** LaTeX math (`$...$` and `$$...$$`), runnable offline Python/JS code blocks (JavaScriptCore built in + a one-click ~18 MB standalone CPython), callouts (`> [!formula]`, `> [!exam]`, collapsible toggles), resizable tables, images, and 5 highlight colors.
- **Import & Export:** Drag `.pdf` (with on-device Vision OCR on scanned pages) or `.docx` files onto any subject notebook; export notes or Subject Cheat Sheets as Markdown (`.md`), PDF (`.pdf`), or Word (`.docx`).
- **Backups & Folder Sync:** Complete LZFSE-compressed snapshots every 5 minutes while you work (exact full restore, single-note recovery, and automatic "Before restore" undo snapshots), earlier version history (**↩ Back**), and conflict-safe two-way sync with iCloud Drive, Google Drive, Dropbox, or any local folder.

### Context-Aware Agentic AI & Study Tools

- **Adaptive Quick Actions & Dual-Pane Scope:** Shows 3 context-sensitive chips based on your current screen or note type (plus **More ▾** for all actions), and supports scoping questions to **Both** open notes when studying side by side.
- **Live In-App Tools:** Let Hydrogen AI plan your week in `Schedule.md`, manage tasks, find which lecture or practice set covers a concept, organize note folders and subjects safely (metadata only, never alters note text), and verify math/code deterministically with offline Python or JavaScriptCore.
- **Works With Any Setup:** Run against a local model (`mlx_lm.server`), Groq Cloud, or **Copy & Paste** mode (no API key: paste replies from ChatGPT, Gemini, or Claude and Hydrogen executes `<tool_call>` actions locally).
- **Local Grammar Check:** Right-click any selection to proofread grammar and spelling using your local model.
- **Cheat Sheets, Reading Practice & Focus:** Auto-collect formula/exam callouts and `$$` blocks across a subject into an exportable cheat sheet, use side-by-side Reading Practice mode, and track progress with the Pomodoro timer, daily focus goal, study streak, and Study Statistics.

### Extras

Unified macOS Settings (`General`, `Appearance`, `AI`, `Sync`, `About`), Focus mode (`⇧⌘F`), custom background wallpapers (with quick peek `⇧⌘B`), Light & Dark themes, an optional menu-bar companion dog, and built-in GitHub Release updates.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘0` / `⌥⌘0` | Study Desk (Home) / Schedule & Tasks |
| `⌘N` / `⌘T` | New note / New note tab |
| `⇧⌘I` | Import PDF or Word (`.docx`) |
| `⇧⌘E` | Export note as Markdown |
| `⌘1` … `⌘9` | Go to tab 1–8 / last tab |
| `⌥⌘→` / `⌥⌘←` | Next / previous tab |
| `⌘W` / `⌥⇧⌘T` | Close tab / Reopen closed tab |
| `⌘\` / `⇧⌘\` | Show a tab beside / Flip sides |
| `⌥⌘1` / `⌥⌘2` / `⌥⌘3` | Edit / Split / Preview |
| `⌘K` / `⌘O` / `⌘P` | Search & Quick Switcher (`#Tags`, `Pinned`, `Trash`, `>Commands`) |
| `⇧⌘A` / `⇧⌘F` | Toggle Hydrogen AI / Focus mode |
| `⇧⌘Y` | Study Statistics |

---

## Installation

1. Go to [Releases](https://github.com/darren6251/hydrogen/releases/latest) and download the latest `.zip` file.
2. Unzip it and drag **Hydrogen.app** into your **Applications** folder.
3. On first launch, if macOS shows an "unidentified developer" warning, right-click **Hydrogen.app → Open** (or allow it in **System Settings → Privacy & Security**).
4. Pick a folder to store your notebook (or pick your existing darNotes folder), and you’re ready to go.

Already installed? Use **Hydrogen ▸ Check for Updates…** to update in place.

---

## License & Contact

**All Rights Reserved.** This repository distributes compiled releases only; the source code is closed source.

Built by **Darren Ng** (yuma 田中). Found a bug or have a feature request?

- **Email:** [darrenng@3-shot.com](mailto:darrenng@3-shot.com)
- **GitHub:** [github.com/darren6251/hydrogen](https://github.com/darren6251/hydrogen)
- **LinkedIn:** [hk.linkedin.com/in/darren6251](https://hk.linkedin.com/in/darren6251)
