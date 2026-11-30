# JRUSS AI TOOL — Teacher's Quick-Start Guide

**JRUSS AI TOOL** is a Windows desktop app built for teachers to turn raw notes, PDFs, Word docs, PowerPoints, or just a quick topic idea into ready-to-teach lesson plans, differentiated worksheets, revision guides, quizzes, homework, PowerPoint decks, and interactive whiteboard slides.

> **100% Private & Local:** Your lesson files, class profiles, and API keys stay on your own computer. Nothing is stored on any external server — the app talks directly from your PC to your chosen AI provider (Google Gemini, OpenAI, or Anthropic Claude).

---

## 1. Installation (Windows)

1. Go to the **[Releases](../../releases)** page on GitHub (on the right-hand side of this page).
2. Under the latest release, download the **`.msi` installer file** (`JRUSS_AI_TOOL_Setup_...msi`).
3. Double-click the downloaded `.msi` file to launch the Windows Installer.
   - *If Windows SmartScreen shows **"Windows protected your PC"**:* click **More info** → **Run anyway**. *(This appears because the app is independently published without a paid corporate certificate.)*
4. Follow the installer wizard (**Next → Accept License → Install → Finish**).
5. Launch **JRUSS AI TOOL** from your **Desktop shortcut** or **Start Menu**.

---

## 2. Getting Your Free AI API Key (2-Minute Setup)

Before generating resources, you need an API key. **Google Gemini** is recommended for teachers because Google's Free Tier gives you generous daily usage at zero cost.

### Option A: Free Google Gemini Key (Recommended)
1. Open **[Google AI Studio (aistudio.google.com/app/apikey)](https://aistudio.google.com/app/apikey)** in your browser.
2. Sign in with a Google account *(a personal `@gmail.com` account usually works best, as some school Google Workspace domains block AI Studio)*.
3. Click **Create API key** → choose **Create key in new project** → copy the key that appears (it starts with `AIza...` or `AQ....`).
4. Open **JRUSS AI TOOL** and click **Engine Settings** (top-right).
5. Paste your key into the **Gemini API Key** box — the app automatically verifies your key and detects your available models.
6. Choose a **Free Tier** model for everyday speed (e.g. **Gemini 3.5 Flash-Lite**, **Gemini 3.5 Flash**, or **Gemini 4 Neon / Carbon**).

### Option B: OpenAI or Anthropic Claude (Paid API Accounts)
- In **Engine Settings**, switch to **OpenAI** (`sk-...`) or **Anthropic Claude** (`sk-ant-...`) and paste your key.
- Each provider's key is remembered separately, so switching between providers won't overwrite your other keys.

---

## 3. How to Use the App (Teacher Walkthrough)

### Step 1: Pick Your Phase
At the top of the screen, toggle between:
- **Secondary / Sixth Form** (KS3, GCSE, A-Level framing & exam command words)
- **Primary** (KS1 & KS2 age-appropriate literacy, phonics/visual cues & scaffolding)

### Step 2: Choose How You Want to Start
- **Source Material Mode (Upload Files):** Drag and drop your existing `.pdf`, `.docx`, `.pptx`, `.txt`, or `.csv` files (e.g. a textbook chapter, scheme of work, or past paper) to tailor them into new resources.
- **Topic / Prompt-Only Mode:** No files? Type a topic (e.g. *"Year 8 Photosynthesis"* or *"GCSE Computer Science — CPU Fetch-Execute Cycle"*) and let the app build the lesson from scratch.

### Step 3: (Optional) Select a Class Profile
- Click **Class Profiles** to save reusable class contexts (e.g. *"Year 10 Set 2 — 28 pupils, 4 EAL, 2 dyslexia-friendly"*).
- Selecting a profile automatically weaves those differentiation needs into every resource you generate.

### Step 4: Choose a Blueprint
Pick what you want to create:
- **Lesson Plan** — Starter, main teaching sequence, AfL checks, and plenary.
- **Worksheet / Practice** — Tiered questions with stretch & support tasks.
- **Revision Guide** — Condensed key knowledge, diagrams/tables, and recall prompts.
- **Quiz / Assessment** — Multiple choice, short-answer, and mark scheme.
- **Homework Task** — Configurable duration (`15`, `30`, `45`, or `60` mins).
- **Presentation Slides** — Structured slide-by-slide teaching deck.
- **Visually Impaired (VI) Resource** — Accessible large-print layout (**Arial 48pt+**, high contrast, clean structure).

Add any extra instructions in **Lesson Focus Directives** (or click the quick inspiration chips like *Exam Technique*, *SEN Scaffolding*, or *Exit Ticket*), then click **Generate**.

### Step 5: Export & Teach
Once generated, you can:
- **Export PDF** (Portrait or Landscape) — clean, print-ready worksheets and handouts.
- **Export PowerPoint (`.pptx`)** — editable slides ready for your classroom board.
- **Convert to VI Resource** — 1-click conversion of any generated output into an accessible Arial 48pt+ large-print document.
- **Whiteboard Mode / Pupil Projector** — present directly full-screen (with built-in classroom timer and teacher notes), or open a clean pupil-only display window on your second screen/projector.
- **Save to Library** — star and save your best lessons locally for instant reuse next term.

---

## 4. Other Tools Hub

Click **Other Tools** in the top header for extra standalone utilities:
- **Flashcard & Match-Up PDF Maker (100% Offline):** Paste `Term : Definition` pairs (or copy 2 columns from Excel/Quizlet) and download a print-ready A4 PDF — choose **Double-Sided Flashcards** (auto-mirrored backs so duplex *Flip on Long Edge* lines up) or a **Match-Up Cut-Out Grid**.
- **Video Transcript → Worksheet & Gap-Fill:** Paste a YouTube link and click **Grab Transcript** (or paste a transcript manually) to generate chronological viewing questions, a cloze gap-fill with a word bank, key vocabulary, and a teacher answer key — then export straight to PDF.
- **Student Name Randomizer & Picker:** Paste a class list for quick, fair cold-calling on your board.

---

## 5. Checking for Updates
Click **Check for Updates** in the header at any time to check GitHub for newer `.msi` releases.

---

*Built by Jamie Russell ([jruss.co.uk](https://www.jruss.co.uk)) — for developers, see [`Installer Info Changing.md`](Installer%20Info%20Changing.md) for WiX MSI packaging notes.*
