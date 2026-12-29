# <img width="104" height="36" alt="Screenshot 2026-12-10 at 7 09 31 PM" src="https://github.com/user-attachments/assets/64c48b80-5a1e-4ffb-869c-b35fafbc6b1a" /> Hydrogen

**Website & live demo:** [hydrogen.3-shot.com](https://hydrogen.3-shot.com/) · **[Download the latest release](https://github.com/darren6251/hydrogen/releases/latest)** · **[Privacy Policy](https://hydrogen.3-shot.com/privacy-policy)**

A fast, native, offline-first study workspace for macOS. Your notes and academic schedule live right on your Mac as plain Markdown files.

> **Latest version:** v3.4.1 · **Platform:** macOS 26.0+ (Apple silicon, M-series)
> **[Download v3.4.1](https://github.com/darren6251/hydrogen/releases/latest)** · **[Try the live demo](https://hydrogen.3-shot.com/)**
>
> *Upgrading from darNotes v2 or Hydrogen v3.0–v3.4? Hydrogen v3.4.1 is an in-place upgrade: your existing notes, subjects, `Schedule.md`, backups, API keys, and `darnotes://` links carry over automatically. (A separate legacy macOS 14+ build is maintained for older Macs.)*

**Built for macOS, light on your battery:** low CPU and memory use, built with Apple’s native frameworks (`SwiftUI`, `AppKit`, `FoundationModels`, `PDFKit`, `QuickLookUI`, `Vision`, `JavaScriptCore`, `UserNotifications`), and 100% usable offline. The internet is only used for optional extras like cloud AI, one-click standalone Python, and update checks.

---

## What’s New in Hydrogen v3.4.1

- **Built-In Apple Intelligence (`FoundationModels`) as Default AI:** Works completely offline right out of the box for quick in-app tools, schedule/task updates, organizing folders, and math/code checks—with a smart **Deep-Study Pre-Check** that recommends frontier Web AI (Copy & Paste) or Cloud AI for heavy conceptual analysis, a live **Context Meter** with **silent auto-compaction**, and a clear hallucination reminder when forcing on-device Apple AI on deep topics.
- **Offline AI Image Input & Batch Schedule Packing:** Drop, paste (`⌘V`), or pick screenshots, academic calendars, timetables, or diagrams right inside Hydrogen AI. Uses macOS 26 structured Vision document/table recognition offline to extract dates and batch-add events straight into `Schedule.md`.
- **Auto-Approved AI Tools With One-Click Undo & Redo:** Live in-app AI tools now auto-approve by default (including sandboxed Python verification) with an optional confirmation toggle in the AI header menu and **Settings → AI** (pasted external `<tool_call>` blocks still show a single batch confirmation card). Every mutating tool chip (`Schedule`, `Tasks`, `Organize notes`) includes a surgical **Undo / Redo** button, plus **↩ Undo all** on multi-action turns—alongside automatic schedule duplicate detection and cleaner upcoming-vs-past filtering.
- **Native Offline PDF, Word & Slides Reader + Cursor-Only OCR:** Dropping `.pdf`, `.docx`, or `.pptx` files opens them natively (`PDFKit` / `QuickLookUI`) with zero automatic full-document OCR lag. Use **OCR Highlight** (or hold `⌥` + drag) to OCR only the exact area you highlight, **Snip** diagrams directly into companion Markdown notes, and view/resize/align **inline images** right inside Docs-like Edit and Document Split mode.
- **Active Recall (`Test Mode` & `Explain Back`):** Press `⇧⌘R` in Preview to selectively blur highlights, definitions, formulas, tables, or heading sections (never random filler words) with click-to-reveal, or open **Explain Back** for blank-page memory checks.
- **Flexible Semesters, Topics & Archiving:** Organize notebooks by **Semester** or **Topic / Space** (Work, Projects, Personal), choose **Course** or **General** notebooks, and right-click any group or notebook to **Archive** it—searchable forever with zero staleness badges.
- **Re-Learn Guide, Feature Tips & Refined Apple-Style Motion:** Re-run the guided walkthrough anytime, discover features via subtle one-time tips, enjoy a personalized Home greeting with kinetic entrance motion and a smooth native Inspector slide for Hydrogen AI (all respecting **Reduce Motion**), plus fixed Markdown rendering in the built-in Update preview.

[Full v3.4.1 release notes →](https://github.com/darren6251/hydrogen/releases/latest)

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

- **Semesters, Topics & Archiving:** Group notebooks by semester or topic/space (Work, Projects, Personal), choose Course or General notebooks, filter on Home, and archive finished groups or notebooks (searchable forever with zero decay badges). Structure notes into **Lectures**, **Tutorials**, **Practice**, and **Other** plus custom subfolders—complete with weekly study-hour goals, practice score trends, and exam/due badges.
- **Browser-Style Note Tabs & Same-Subject Breadcrumb:** Open multiple notes in tabs (`⌘1`–`⌘9`, `⌘T`, `⌘W`) that remember their own view mode and scroll position, or jump between sibling notes in the current subject from the editor header.
- **Drag-to-Split Dual Panes & Finder-Like Drag-and-Drop (`⌘\`):** Drag notes directly onto subjects, type tabs, type sections, folders, or the breadcrumb bar to organize them—or drag any tab/recent note onto the left or right half of the editor to compare two notes side by side with a resizable divider, outline jump, highlighting, and flip sides.

### Flexible Markdown Editor & Native Document Workflow

- **Three Modes:**
  - **Edit (`⌥⌘1`):** Clean, formatted Google Docs–style writing with inline images, tables, checkboxes, and hidden Markdown syntax.
  - **Split (`⌥⌘2`):** Side-by-side raw Markdown and live preview (or native document + companion notes) with linked scrolling, a draggable reading line, and word selection mirroring.
  - **Preview (`⌥⌘3`) & Test Mode (`⇧⌘R`):** Distraction-free reading with native text selection, macOS Look Up / Translate, one-click highlighting, selective **Test Mode** recall blur, and **Explain Back** blank-page recall.
- **Native PDF, Word & Slides Reader:** Drop `.pdf`, `.docx`, or `.pptx` files onto any notebook or folder to read natively offline (`PDFKit` / `QuickLookUI`) with zero auto-OCR lag, selective cursor-only Vision OCR (`⌥` + drag), diagram **Snip** straight into companion notes, and export to Markdown (`.md`), PDF (`.pdf`), or Word (`.docx`).
- **Rich Study Syntax & Pinch-to-Zoom:** LaTeX math (`$...$` and `$$...$$`), runnable offline Python/JS code blocks (JavaScriptCore / `jsc` + a one-click, SHA-256-verified standalone CPython), callouts (`> [!formula]`, `> [!exam]`, collapsible toggles), resizable tables, per-subject images, 5 highlight colors, and smooth 70%–200% zoom via trackpad pinch or `⌘=` / `⌘-` / `⇧⌘0`.
- **Backups & Folder Sync:** Complete LZFSE-compressed snapshots every 5 minutes while you work (exact full restore, single-note recovery, and automatic "Before restore" undo snapshots), earlier version history (**↩ Back**), and conflict-safe two-way sync with iCloud Drive, Google Drive, Dropbox, or any local folder.

### Context-Aware Agentic AI & Study Tools

- **Built-In Apple Intelligence + Any Setup:** Starts ready offline with macOS 26 **Apple Intelligence (`FoundationModels`)** for quick tools, schedule/task updates, and organizing—with a smart deep-study pre-check and live context meter (auto-compacting long chats). Switch anytime to **Copy & Paste** (recommended for deep conceptual studying with ChatGPT, Gemini, or Claude), **Cloud** (**Groq**, **OpenAI**, **OpenRouter**, **DeepSeek**, **Google Gemini**, or **Custom** BYOK stored per provider in macOS Keychain), or your **Own Local server** (`mlx_lm.server`).
- **Offline Image Input & Live In-App Tools (With One-Click Undo):** Drop or paste calendars, timetables, and screenshots directly into Hydrogen AI to batch-pack `Schedule.md`. Let Hydrogen AI manage events (with duplicate merging/deduplication), track tasks, search lectures, organize folders safely (metadata-only, never touches note text), and verify math/code in an isolated offline Python/JS sandbox—with auto-approved live tools (toggleable in Settings) and instant per-action **Undo / Redo** (plus **Undo all**).
- **Adaptive Quick Actions & Dual-Pane Scope:** Shows context-sensitive chips based on your current screen or note type (plus **More ▾**), renders live Markdown and math while streaming, and scopes questions to **Both** open notes when studying side by side.
- **Local Grammar Check, Cheat Sheets, Reading Practice & Focus:** Right-click any selection to proofread offline, auto-collect formula/exam callouts and `$$` blocks into an exportable Subject Cheat Sheet, use side-by-side Reading Practice mode, and track progress with the Pomodoro timer, daily focus goal, study streak, and Study Statistics.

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
| `⇧⌘R` | Toggle Test Mode (Active Recall in Preview) |
| `⌘=` / `⌘-` / `⇧⌘0` | Zoom in / Zoom out / Actual size (or trackpad pinch) |
| `⌘K` / `⌘O` / `⌘P` | Search / Quick Switcher / Command Palette |
| `⇧⌘A` / `⇧⌘F` | Toggle Hydrogen AI / Focus mode |
| `⇧⌘Y` | Study Statistics |

---

## Installation

1. Go to [Releases](https://github.com/darren6251/hydrogen/releases/latest) (or visit [hydrogen.3-shot.com](https://hydrogen.3-shot.com/)), scroll down to **Assets**, and download **`Hydrogen.3.4.1.dmg`** (recommended) or **`Hydrogen.3.4.1.zip`**. *(Skip `Source code (zip)` and `Source code (tar.gz)`.)*
2. Open the `.dmg` (or unzip the `.zip`) and drag **Hydrogen.app** into your **Applications** folder.
3. On first launch, if macOS shows an *"unidentified developer"* warning, click **Done**, open **System Settings → Privacy & Security**, scroll down to **Security**, and click **Open Anyway** next to Hydrogen (one-time step):

<img width="746" height="320" alt="Screenshot 2026-12-01 at 6 17 36 PM" src="https://github.com/user-attachments/assets/38df2f72-35b0-483a-a7ef-9613ba39a84a" />

4. Pick a folder to store your notebook (or pick your existing darNotes/Hydrogen folder), follow the optional setup guide if starting fresh, and you’re ready to go.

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


