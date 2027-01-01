# <img width="104" height="36" alt="Screenshot 2026-12-10 at 7 09 31 PM" src="https://github.com/user-attachments/assets/64c48b80-5a1e-4ffb-869c-b35fafbc6b1a" /> Hydrogen

**Website & live demo:** [hydrogen.3-shot.com](https://hydrogen.3-shot.com/) · **[Download the latest release](https://github.com/darren6251/hydrogen/releases/latest)** · **[Account Portal](https://hydrogen.3-shot.com/account)** · **[Privacy Policy](https://hydrogen.3-shot.com/privacy-policy)**

A fast, native, offline-first study workspace for macOS. Your notes, documents, and academic schedule live right on your Mac as plain Markdown and native files.

> **Latest version:** v3.5 · **Platform:** macOS 26.0+ (Apple silicon, M-series)
> **[Download v3.5](https://github.com/darren6251/hydrogen/releases/latest)** · **[Try the live demo](https://hydrogen.3-shot.com/)**
>
> *Upgrading from darNotes v2 or Hydrogen v3.0–v3.4.1? Hydrogen v3.5 is an in-place upgrade: your existing notes, subjects, `Schedule.md`, backups, API keys, synced files, and `darnotes://` links carry over automatically. (A separate legacy macOS 14+ build is maintained for older Macs.)*

**Built for macOS, light on your battery:** low CPU and memory use, built with Apple’s native frameworks (`SwiftUI`, `AppKit`, `FoundationModels`, `PDFKit`, `QuickLookUI`, `Vision`, `ImageIO`, `JavaScriptCore`, `UserNotifications`), and 100% usable offline. The internet is only used when you explicitly use optional extras like Web Sharing, Cloud AI, one-click standalone Python, or update checks.

---

## What’s New in Hydrogen v3.5

- **Optional Web Sharing (Notes, Folders & Whole Notebooks):** Publish clean, read-only web links (`hydrogen.3-shot.com/s/…`) for a single note, a folder, or a whole notebook—complete with a selective note checklist, optional off-main-thread compressed images (≤ 1000 px JPEG), live server-synced quotas (Free starts with **5 active links**, up to **20 notes** & **10 images** per link), and subtle **`🌐 Shared`** badges on shared notebooks, folders, and notes.
- **Preview-First Reader (Browser & Native Mac App):** Anyone with your link can read anonymously in any browser (with KaTeX math, callouts, interactive cloze blanks, zoomable images, and a sidebar for Folders/Notebooks) or click **Open in Hydrogen** to preview natively inside Hydrogen **with no sign-in and no forced import**—with optional one-click **Save This Note** or **Import All**. Manage your synced profile and active links anytime at [hydrogen.3-shot.com/account](https://hydrogen.3-shot.com/account).
- **Notebook Overview & Intro Sidebar:** Every notebook (active or archived, Course or General) now has a toggleable **Overview** panel on the left of the page for your subject intro/description, custom **Labels & Links** (with auto-clickable URLs and Course/General presets), and **Pinned Files & Handouts** (attach, pin, or drag-and-drop PDFs, specs, and key notes)—synced in metadata, shareable with notebooks, and fed compactly into Hydrogen AI context.
- **Full-Window Pro Settings (`⌘,`):** Redesigned Settings with searchable sidebar navigation (**General**, **Appearance**, **AI Assistant**, **Sync & Backups**, **Account & Share**, **About & Trash**), live sync/quota badges, and a top-bar Account pill.
- **Same-Hierarchy Document Sync & Real Synced PDF Highlights:** Attached PDF, Word (`.docx`), PowerPoint (`.pptx`), and RTF files now sync directly inside your normal notebook folder structure beside your `.md` files (with automatic migration from legacy `_files/` and automatic orphan cleanup). Highlights made in Hydrogen’s native PDF reader now save atomically directly into the real `.pdf` file and sync cleanly with macOS Preview and your other Macs.
- **Rock-Solid Note Drag-and-Drop & Share Safety:** Fixed note dragging onto folders, type tabs, breadcrumbs, and notebook covers with a unified drop handler; added live-share delete warnings (*Delete & Unshare* vs *Delete Locally Only*), multi-tab size-limit warnings, and direct hosted Privacy Policy links.

[Full v3.5 release notes →](https://github.com/darren6251/hydrogen/releases/latest)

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

### Organized for Studying (and Everything Else)

- **Notebook Overview Sidebar:** Keep each notebook’s intro/syllabus, clickable **Labels & Links**, and **Pinned Files & Handouts** visible on the left of the subject page—for both active and archived notebooks, Course or General.
- **Semesters, Topics & Archiving:** Group notebooks by semester or topic/space (Work, Projects, Personal), choose Course or General notebooks, filter on Home, and archive finished groups or notebooks (searchable forever with zero decay badges). Structure notes into **Lectures**, **Tutorials**, **Practice**, and **Other** plus custom subfolders—complete with weekly study-hour goals, practice score trends, and exam/due badges.
- **Browser-Style Note Tabs & Same-Subject Breadcrumb:** Open multiple notes in tabs (`⌘1`–`⌘9`, `⌘T`, `⌘W`) that remember their own view mode and scroll position, or jump between sibling notes in the current subject from the editor header.
- **Drag-to-Split Dual Panes & Finder-Like Drag-and-Drop (`⌘\`):** Drag notes directly onto subjects, type tabs, type sections, folders, or the breadcrumb bar to organize them—or drag any tab/recent note onto the left or right half of the editor to compare two notes side by side with a resizable divider, outline jump, highlighting, and flip sides.

### Flexible Markdown Editor & Native Document Workflow

- **Three Modes:**
  - **Edit (`⌥⌘1`):** Clean, formatted Google Docs–style writing with inline images, tables, checkboxes, and hidden Markdown syntax.
  - **Split (`⌥⌘2`):** Side-by-side raw Markdown and live preview (or native document + companion notes) with linked scrolling, a draggable reading line, and word selection mirroring.
  - **Preview (`⌥⌘3`) & Test Mode (`⇧⌘R`):** Distraction-free reading with native text selection, macOS Look Up / Translate, one-click highlighting, selective **Test Mode** recall blur, and **Explain Back** blank-page recall.
- **Native PDF, Word & Slides Reader + Synced PDF Highlights:** Drop `.pdf`, `.docx`, `.pptx`, or `.rtf` files onto any notebook or folder to read natively offline (`PDFKit` / `QuickLookUI`) with zero auto-OCR lag, selective cursor-only Vision OCR (`⌥` + drag), real embedded PDF highlights that sync directly in the `.pdf` file, diagram **Snip** straight into companion notes, and export to Markdown (`.md`), PDF (`.pdf`), or Word (`.docx`).
- **Rich Study Syntax & Pinch-to-Zoom:** LaTeX math (`$...$` and `$$...$$`), runnable offline Python/JS code blocks (JavaScriptCore / `jsc` + a one-click, SHA-256-verified standalone CPython), callouts (`> [!formula]`, `> [!exam]`, collapsible toggles), resizable tables, per-subject images, 5 highlight colors, and smooth 70%–200% zoom via trackpad pinch or `⌘=` / `⌘-` / `⇧⌘0`.
- **Backups & Folder Sync:** Complete LZFSE-compressed snapshots every 5 minutes while you work (exact full restore, single-note recovery, and automatic "Before restore" undo snapshots), earlier version history (**↩ Back**), and conflict-safe two-way sync with iCloud Drive, Google Drive, Dropbox, or any local folder (with notes and attached documents stored cleanly in the same folder hierarchy).

### Optional Web Sharing (Preview-First)

- **Share Notes, Folders, or Whole Notebooks:** Sign in optionally with Google to publish read-only snapshots to `hydrogen.3-shot.com/s/…` (Free starts with 5 active links, up to 20 Markdown notes and 10 compressed images per link). Manage your profile and active shares in Hydrogen or at [hydrogen.3-shot.com/account](https://hydrogen.3-shot.com/account).
- **Read in Browser or Preview in Hydrogen:** Recipients never need an account—they can read directly on the web or open the link inside Hydrogen for Mac to preview read-only before deciding whether to import. Unsharing deletes the published copy immediately.

### Context-Aware Agentic AI & Study Tools

- **Built-In Apple Intelligence + Any Setup:** Starts ready offline with macOS 26 **Apple Intelligence (`FoundationModels`)** for quick tools, schedule/task updates, and organizing—with a smart deep-study pre-check and live context meter (auto-compacting long chats). Switch anytime to **Copy & Paste** (recommended for deep conceptual studying with ChatGPT, Gemini, or Claude), **Cloud** (**Groq**, **OpenAI**, **OpenRouter**, **DeepSeek**, **Google Gemini**, or **Custom** BYOK), or your **Own Local server** (`mlx_lm.server`).
- **Offline Image Input & Live In-App Tools (With One-Click Undo):** Drop or paste calendars, timetables, and screenshots directly into Hydrogen AI to batch-pack `Schedule.md`. Let Hydrogen AI manage events (with duplicate merging/deduplication), track tasks, search lectures, read your notebook Overview/Labels, organize folders safely (metadata-only, never touches note text), and verify math/code in an isolated offline Python/JS sandbox—with auto-approved live tools (toggleable in Settings) and instant per-action **Undo / Redo** (plus **Undo all**).
- **Adaptive Quick Actions & Dual-Pane Scope:** Shows context-sensitive chips based on your current screen or note type (plus **More ▾**), renders live Markdown and math while streaming, and scopes questions to **Both** open notes when studying side by side.
- **Local Grammar Check, Cheat Sheets, Reading Practice & Focus:** Right-click any selection to proofread offline, auto-collect formula/exam callouts and `$$` blocks into an exportable Subject Cheat Sheet, use side-by-side Reading Practice mode, and track progress with the Pomodoro timer, daily focus goal, study streak, and Study Statistics.

### Extras

Full-window macOS Settings (`General`, `Appearance`, `AI Assistant`, `Sync & Backups`, `Account & Share`, `About & Trash`), Focus mode (`⇧⌘F`), custom background wallpapers (with quick peek `⇧⌘B`), Light & Dark themes, Reduce Motion–aware animations, an optional menu-bar companion dog, and built-in GitHub Release updates.

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `⌘0` / `⌥⌘0` | Study Desk (Library) / Schedule & Tasks |
| `⌘N` / `⌘T` | New note / New note tab |
| `⇧⌘I` | Import PDF, Word (`.docx`), or PowerPoint (`.pptx`) |
| `⇧⌘E` | Export note as Markdown |
| `⌘1` … `⌘9` | Go to tab 1–8 / last tab |
| `⌥⌘→` / `⌥⌘←` | Next / previous tab |
| `⌘W` / `⌥⇧⌘T` | Close tab / Reopen closed tab |
| `⌘\` / `⇧⌘\` | Show a tab beside / Flip sides |
| `⌥⌘1` / `⌥⌘2` / `⌥⌘3` | Edit / Split / Preview |
| `⇧⌘R` | Toggle Test Mode (Active Recall in Preview) |
| `⌘=` / `⌘-` / `⇧⌘0` | Zoom in / Zoom out / Actual size (or trackpad pinch) |
| `⌘K` / `⌘O` / `⌘P` | Search / Quick Switcher / Command Palette |
| `⇧⌘A` / `⇧⌘F` | Toggle Hydrogen AI / Focus mode |
| `⇧⌘Y` / `⌘,` | Study Statistics / Settings |

---

## Installation

1. Go to [Releases](https://github.com/darren6251/hydrogen/releases/latest) (or visit [hydrogen.3-shot.com](https://hydrogen.3-shot.com/)), scroll down to **Assets**, and download **`Hydrogen.3.5.dmg`** (recommended) or **`Hydrogen.3.5.zip`**. *(Skip `Source code (zip)` and `Source code (tar.gz)`.)*
2. Open the `.dmg` (or unzip the `.zip`) and drag **Hydrogen.app** into your **Applications** folder.
3. On first launch, if macOS shows an *"unidentified developer"* warning, click **Done**, open **System Settings → Privacy & Security**, scroll down to **Security**, and click **Open Anyway** next to Hydrogen (one-time step):

<img width="746" height="320" alt="Screenshot 2026-12-01 at 6 17 36 PM" src="https://github.com/user-attachments/assets/38df2f72-35b0-483a-a7ef-9613ba39a84a" />

4. Pick a folder to store your notebook (or pick your existing darNotes/Hydrogen folder), follow the optional setup guide if starting fresh, and you’re ready to go.

Already installed? Use **Hydrogen ▸ Check for Updates…** to update in place.

---

## License, Privacy & Contact

**All Rights Reserved.** This repository distributes compiled releases only; the source code is closed source.

Read how Hydrogen handles your local files, optional Web Sharing, and optional AI features in our [Privacy Policy](https://hydrogen.3-shot.com/privacy-policy).

Built by **Darren Ng** (yuma 田中). Found a bug or have a feature request?

- **Website:** [hydrogen.3-shot.com](https://hydrogen.3-shot.com/)
- **Account Portal:** [hydrogen.3-shot.com/account](https://hydrogen.3-shot.com/account)
- **Privacy & Contact:** [hydrogen.3-shot.com/privacy-policy#contact](https://hydrogen.3-shot.com/privacy-policy#contact)
- **Email:** [darrenng@3-shot.com](mailto:darrenng@3-shot.com)
- **GitHub:** [github.com/darren6251/hydrogen](https://github.com/darren6251/hydrogen)
- **LinkedIn:** [hk.linkedin.com/in/darren6251](https://hk.linkedin.com/in/darren6251)
