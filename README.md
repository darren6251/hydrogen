# <img width="104" height="36" alt="Screenshot 2026-12-10 at 7 09 31 PM" src="https://github.com/user-attachments/assets/64c48b80-5a1e-4ffb-869c-b35fafbc6b1a" /> Hydrogen

**Website & live demo:** [hydrogen.3-shot.com](https://hydrogen.3-shot.com/) · **[Download the latest release](https://github.com/darren6251/hydrogen/releases/latest)** · **[Privacy Policy](https://hydrogen.3-shot.com/privacy-policy)**

A fast, native, offline-first study workspace for macOS. Your notes and academic schedule live right on your Mac as plain Markdown files.

> **Latest version:** v3.4.0 · **Platform:** macOS 14.0+ (Apple silicon, M-series)
> **[Download v3.4.0](https://github.com/darren6251/hydrogen/releases/latest)** · **[Try the live demo](https://hydrogen.3-shot.com/)**
>
> *Upgrading from darNotes v2 or Hydrogen v3.0–v3.3? Hydrogen v3.4 is an in-place upgrade: your existing notes, subjects, `Schedule.md`, backups, Groq API key, and `darnotes://` links carry over automatically. On first sync connect, any older root `_images/` folder is automatically backed up to `_images-backup-<timestamp>/` before images are organized per subject.*

**Built for macOS, light on your battery:** low CPU and memory use, built with Apple’s native frameworks (`SwiftUI`, `AppKit`, `PDFKit`, `Vision`, `JavaScriptCore`, `UserNotifications`), and 100% usable offline. The internet is only used for optional extras like cloud AI, one-click standalone Python, and update checks.

---

## What’s New in Hydrogen v3.4.0

- **Subject Years & Semesters:** Group subjects by term (such as `2026 Sem 1`, `2026 Sem 2`, or any custom label), filter them on the Study Desk, and sync them into `<Semester>/<Subject>/` Finder folders. Moving an existing subject to a new semester asks before moving its folder and keeps its images linked.
- **Safer Per-Subject Image Storage:** Synced images now live inside each subject’s own `_images/` folder (plus `Unsorted/_images/` and `_trash/_images/`). Moving a note across subjects, folders, or trash automatically updates its relative image links, with a safety backup (`_images-backup-<timestamp>/`) created on first migration and safe decoding for PNG, GIF, WebP, and HEIC images.
- **Multiple Cloud AI Providers & Live Markdown:** Cloud mode now supports **Groq**, **OpenAI**, **OpenRouter**, **DeepSeek**, **Google Gemini**, and **Custom** OpenAI-compatible endpoints—each stored in its own macOS Keychain entry (existing Groq keys carry over automatically). Streaming AI replies now render formatted Markdown and math live as tokens arrive.
- **AI Tool Confirmations & Safer Code Execution:** Destructive or code-running tools (`delete_schedule_event`, `delete_task`, `organize_notes`, `run_python`) pause for your approval (**Run Selected**, **Run All**, or **Skip**), including for pasted `<tool_call>` blocks. Python runs in an isolated temporary folder with a stripped environment (no API keys or tokens) and a hard timeout, JavaScript runs in macOS’s `jsc` helper subprocess when available, and standalone Python downloads verify SHA-256 checksums.
- **Trackpad Pinch-to-Zoom:** Zoom notes smoothly between 70% and 200% with trackpad pinch gestures, `⌘=` / `⌘-` / `⇧⌘0` (keeping `⌘0` for Library), or click the percentage pill in the status bar to reset to 100%.
- **Finder-Like Drag-and-Drop:** Clearer highlights, drop feedback, and target labels when dragging notes onto subjects, type tabs, type sections, folders, and the breadcrumb bar (including dragging a note back out of a folder), plus dropping PDF or Word files straight onto a folder—while keeping drag-to-split intact.
- **Smoother Apple-Style Animations:** Shared spring transitions that respect macOS **Reduce Motion**, sliding highlights across tabs and filters, animated hover and drag-and-drop feedback, directional setup-guide steps, gliding folder/dialog transitions, and subtle rolling numbers—with zero idle background loops.
- **First-Time Setup Guide, Keychain Notice & Privacy Policy:** Added an optional 4-step walkthrough for brand-new notebooks (also in **Settings → General** and **Help → Run Setup Guide…**), a clear one-time notice before macOS asks for Keychain access (Local and Copy & Paste users are no longer prompted on launch), and a full offline-ready [Privacy Policy](https://hydrogen.3-shot.com/privacy-policy) linked from the initial folder screen, **Settings → About**, **Help**, Home footer, and setup guide.

[Full v3.4.0 release notes →](https://github.com/darren6251/hydrogen/releases/latest)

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

- **Two-Way `Schedule.md` Sync:** Your calendar (classes, exams, and deadlines) is stored in human-readable Markdown right inside your notebook folder:

  ```markdown
  # Schedule

  ## 2026-12
  - 2026-12-09 | 14:00-16:00 | CS2040 Lecture | LT19
  - 2026-12-10 | All day | Final Project Submission | Canvas
  - 2026-12-12 | 09:30-11:00 | Dentist Appointment
  ```

- **Study Desk Overview:** See your **Next Up** exam or class countdown, **Pick up where you stopped** with a one-click Pomodoro resume, **Today’s Loop** tasks with course-code auto-tagging, the **Momentum** daily focus goal ring, and your **Where you left off** activity log.
- **Smart Offline Quick-Add & `.ics` Import:** Type natural-language events and tasks offline (powered by macOS `NSDataDetector`) or import your university `.ics` timetable with case-preserved time zones and recurring rule (`RRULE`) expansion.
- **10:30 PM Night-Before Reminders:** Optional native macOS notifications covering the next 30 days of classes or deadlines, with zero background polling.

### Organized for Studying

- **Semesters & Active Subject Notebooks:** Group subjects by year/semester, filter by term on Home, and structure notes into **Lectures**, **Tutorials**, **Practice**, and **Other** plus custom subfolders—complete with weekly study-hour goals, practice score trends, exam/due badges, and Fresh/Cooling/Cold recency indicators.
- **Browser-Style Note Tabs & Same-Subject Breadcrumb:** Open multiple notes in tabs (`⌘1`–`⌘9`, `⌘T`, `⌘W`) that remember their own view mode and scroll position, or jump between sibling notes in the current subject from the editor header.
- **Drag-to-Split Dual Panes & Finder-Like Drag-and-Drop (`⌘\`):** Drag notes directly onto subjects, type tabs, type sections, folders, or the breadcrumb bar to organize them—or drag any tab/recent note onto the left or right half of the editor to compare two notes side by side with a resizable divider, outline jump, highlighting, and flip sides.

### Flexible Markdown Editor & Document Workflow

- **Three Modes:**
  - **Edit (`⌥⌘1`):** Clean, formatted Google Docs–style writing with inline tables, checkboxes, and hidden Markdown syntax.
  - **Split (`⌥⌘2`):** Side-by-side raw Markdown and live preview with linked scrolling, a draggable reading line, and word selection mirroring.
  - **Preview (`⌥⌘3`):** Distraction-free reading (the formatting bar auto-hides) with native text selection, macOS Look Up / Translate, and one-click highlighting.
- **Rich Study Syntax & Pinch-to-Zoom:** LaTeX math (`$...$` and `$$...$$`), runnable offline Python/JS code blocks (JavaScriptCore / `jsc` + a one-click, SHA-256-verified standalone CPython), callouts (`> [!formula]`, `> [!exam]`, collapsible toggles), resizable tables, per-subject images, 5 highlight colors, and smooth 70%–200% zoom via trackpad pinch or `⌘=` / `⌘-` / `⇧⌘0`.
- **Import & Export:** Drag `.pdf` (with on-device Vision OCR on scanned pages) or `.docx` files onto any subject notebook or folder; export notes or Subject Cheat Sheets as Markdown (`.md`), PDF (`.pdf`), or Word (`.docx`).
- **Backups & Folder Sync:** Complete LZFSE-compressed snapshots every 5 minutes while you work (exact full restore, single-note recovery, and automatic "Before restore" undo snapshots), earlier version history (**↩ Back**), and conflict-safe two-way sync with iCloud Drive, Google Drive, Dropbox, or any local folder.

### Context-Aware Agentic AI & Study Tools

- **Adaptive Quick Actions & Dual-Pane Scope:** Shows 3 context-sensitive chips based on your current screen or note type (plus **More ▾** for all actions), renders live Markdown and math while streaming, and supports scoping questions to **Both** open notes when studying side by side.
- **Live In-App Tools (With Approval Cards):** Let Hydrogen AI plan your week in `Schedule.md`, manage tasks, find which lecture or practice set covers a concept, organize note folders and subjects safely, and verify math/code with offline Python or JavaScript—with explicit confirmation before destructive or code-running actions.
- **Works With Any Setup:** Run locally with `mlx_lm.server`, connect **Groq**, **OpenAI**, **OpenRouter**, **DeepSeek**, **Google Gemini**, or any **Custom** OpenAI-compatible endpoint (API keys stored per provider in macOS Keychain, never plaintext), or use **Copy & Paste** mode with no API key (paste replies from ChatGPT, Gemini, or Claude and review/run `<tool_call>` actions locally).
- **Local Grammar Check:** Right-click any selection to proofread grammar and spelling using your local model.
- **Cheat Sheets, Reading Practice & Focus:** Auto-collect formula/exam callouts and `$$` blocks across a subject into an exportable cheat sheet, use side-by-side Reading Practice mode, and track progress with the Pomodoro timer, daily focus goal, study streak, and Study Statistics.

### Extras

Unified macOS Settings (`General`, `Appearance`, `AI`, `Sync`, `About`), Focus mode (`⇧⌘F`), custom background wallpapers (with quick peek `⇧⌘B`), Light & Dark themes, Reduce Motion–aware animations, an optional menu-bar companion dog, and built-in GitHub Release updates.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘0` / `⌥⌘0` | Study Desk (Library) / Schedule & Tasks |
| `⌘N` / `⌘T` | New note / New note tab |
| `⇧⌘I` | Import PDF or Word (`.docx`) |
| `⇧⌘E` | Export note as Markdown |
| `⌘1` … `⌘9` | Go to tab 1–8 / last tab |
| `⌥⌘→` / `⌥⌘←` | Next / previous tab |
| `⌘W` / `⌥⇧⌘T` | Close tab / Reopen closed tab |
| `⌘\` / `⇧⌘\` | Show a tab beside / Flip sides |
| `⌥⌘1` / `⌥⌘2` / `⌥⌘3` | Edit / Split / Preview |
| `⌘=` / `⌘-` / `⇧⌘0` | Zoom in / Zoom out / Actual size (or trackpad pinch) |
| `⌘K` / `⌘O` / `⌘P` | Search / Quick Switcher / Command Palette |
| `⇧⌘A` / `⇧⌘F` | Toggle Hydrogen AI / Focus mode |
| `⇧⌘Y` | Study Statistics |

---

## Installation

1. Go to [Releases](https://github.com/darren6251/hydrogen/releases/latest) (or visit [hydrogen.3-shot.com](https://hydrogen.3-shot.com/)) and download the latest `.zip` file.
2. Unzip it and drag **Hydrogen.app** into your **Applications** folder.
3. On first launch, if macOS shows an "unidentified developer" warning, right-click **Hydrogen.app → Open** (or allow it in **System Settings → Privacy & Security**).

<img width="746" height="320" alt="Screenshot 2026-12-01 at 6 17 36 PM" src="https://github.com/user-attachments/assets/38df2f72-35b0-483a-a7ef-9613ba39a84a" />

5. Pick a folder to store your notebook (or pick your existing darNotes/Hydrogen folder), follow the optional 4-step setup guide if starting fresh, and you’re ready to go.

Already installed? Use **Hydrogen ▸ Check for Updates…** to update in place.

---

## License, Privacy & Contact

**All Rights Reserved.** This repository distributes compiled releases only; the source code is closed source.

Read how Hydrogen handles your local files and optional AI features in our [Privacy Policy](https://hydrogen.3-shot.com/privacy-policy).

Built by **Darren Ng** (yuma 田中). Found a bug or have a feature request?

- **Website:** [hydrogen.3-shot.com](https://hydrogen.3-shot.com/)
- **Privacy & Contact:** [hydrogen.3-shot.com/privacy-policy#contact](https://hydrogen.3-shot.com/privacy-policy#contact)
- **Email:** [darrenng@3-shot.com](mailto:darrenng@3-shot.com)
- **GitHub:** [github.com/darren6251/hydrogen](https://github.com/darren6251/hydrogen)
- **LinkedIn:** [hk.linkedin.com/in/darren6251](https://hk.linkedin.com/in/darren6251)


