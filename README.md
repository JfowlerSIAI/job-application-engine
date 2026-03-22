# Job Application Engine

An AI-powered job search and application system built on [Claude Code](https://claude.ai/claude-code). It searches job boards, tailors resumes, drafts cover letters, fills application forms via browser control, and tracks everything.

The core of the project is `CLAUDE.md` — an operating manual that turns Claude Code into an autonomous job application agent with safety gates, knowledge building, and humanized writing.

## What This Is

This isn't traditional software. There's no `main.py` or build step. The entire engine is a set of instructions, templates, and knowledge structures that Claude Code follows when you work with it. Think of it as a prompt architecture for job searching.

**Key design decisions:**
- **Never auto-submit**: The agent always pauses at the submission screen and requires explicit human confirmation. Your career is too important for accidental submissions.
- **Ask before guessing**: Unknown application questions get asked to you once, then stored for reuse.
- **Truthful tailoring**: Resumes are reordered and condensed, never fabricated. The agent emphasizes relevant experience, it doesn't invent it.
- **Knowledge building**: Every interaction teaches the system. Application questions, platform quirks, and what works all get captured for next time.
- **Humanized writing**: Cover letters follow specific anti-AI-detection rules — no corporate speak, varied sentence rhythm, specific numbers, and a voice calibrated to sound like a real person.

## Setup

### Prerequisites
- [Claude Code](https://claude.ai/claude-code) installed and authenticated
- Browser control capability (Claude Chrome or equivalent)

### Getting Started

1. Clone this repo
2. Copy the example files to create your personal versions:
   ```bash
   cp config/profile.example.yml config/profile.yml
   cp config/job_preferences.example.yml config/job_preferences.yml
   cp knowledge/qa_bank.example.yml knowledge/qa_bank.yml
   cp resumes/master_resume.example.md resumes/master_resume.md
   cp tracking/applications_master.example.csv tracking/applications_master.csv
   ```
3. Edit `config/profile.yml` with your personal details (name, phone, email, education, background). This file is gitignored — your data never gets committed.
4. Edit `resumes/master_resume.md` — follow the template structure with your real experience. This is the source of truth the agent tailors from for each application.
5. Edit `config/job_preferences.yml` with your actual job search criteria
6. Edit `knowledge/qa_bank.yml` with your standard application answers
7. **Verify browser control**: Make sure Claude Code has browser access, and log into your primary job platforms (LinkedIn, etc.) before starting
8. Open Claude Code in this directory and say: "search mode" or "apply to [job URL]"

## How It Works

### Working Modes

| Mode | Trigger | What It Does |
|------|---------|-------------|
| **Search** | "search mode" | Opens job platforms, evaluates fit, saves promising jobs |
| **Apply** | "apply to [job]" | Tailors resume, drafts cover letter, fills forms, pauses before submit |
| **Track** | "track mode" | Reviews application statuses, flags stale apps, generates logs |
| **Learn** | Automatic | Captures new Q&A, platform quirks, and patterns as you go |

### Application Flow

```
Job URL received
    |
    v
Evaluate fit against job_preferences.yml
    |
    v
Fit score: Good (>70) / Maybe (40-70) / Poor (<40)
    |
    v
If Good: create application folder
    |
    v
Generate tailored resume + cover letter
    |
    v
Present materials for your approval
    |
    v
Fill application form fields from qa_bank.yml
    |
    v
STOP at submission screen (screenshot + confirm)
    |
    v
Submit, capture confirmation, update tracking
```

### Safety Gates

The agent will **always** pause and ask you before:
- Submitting any application
- Answering a question it hasn't seen before
- Creating accounts on new platforms
- Any action that could send data externally

## Directory Structure

```
CLAUDE.md                              # The engine (agent operating manual)
config/
  profile.yml                          # Your personal details (gitignored)
  profile.example.yml                  # Template
  job_preferences.yml                  # Your job search criteria (gitignored)
  job_preferences.example.yml          # Template
knowledge/
  qa_bank.yml                          # Your stored Q&A answers (gitignored)
  qa_bank.example.yml                  # Template
  scratchpads/
    application_patterns.md            # What works / what doesn't
    platform_notes.md                  # ATS and platform quirks
resumes/
  master_resume.md                     # Your source-of-truth resume (gitignored)
  master_resume.example.md             # Template showing required structure
applications/
  active/                              # In-progress applications (gitignored)
  submitted/                           # Completed applications (gitignored)
  closed/                              # Rejected/withdrawn (gitignored)
jobs/
  discovered/                          # Search results (gitignored)
  rejected/                            # Poor-fit jobs with reasons (gitignored)
tracking/
  applications_master.csv              # Application tracking (gitignored)
  applications_master.example.csv      # CSV header template
  daily_logs/                          # Daily activity logs (gitignored)
```

## Customization

### Resume Tailoring

The agent reads your master resume and tailors it per-application by:
1. Identifying key requirements and keywords from the job description
2. Selecting and reordering relevant experience
3. Adjusting the summary for the specific role
4. Removing less relevant sections
5. Documenting all tailoring decisions

### The Humanizer

Cover letters follow strict anti-AI-detection rules defined in CLAUDE.md:
- No "I'm excited to..." or "I'm thrilled to..." openers
- No corporate speak ("leverage", "utilize", "synergy")
- No em dashes
- Varied sentence rhythm (short mixed with long)
- Specific numbers, not vague claims
- No more than 2 consecutive sentences starting with "I"
- Contractions are fine

Edit the Humanizer section in CLAUDE.md to match your own voice.

### Knowledge Building

The QA bank grows automatically as you apply. First time the agent encounters "What are your salary expectations?" — it asks you. Your answer gets stored and reused for every future application.

Categories: work authorization, availability, compensation, personal, demographics, education, references, custom questions.

## Privacy

All personal data stays local via `.gitignore`:
- `config/profile.yml` — your name, phone, email, background
- `config/job_preferences.yml` — your job criteria and salary targets
- `knowledge/qa_bank.yml` — your application answers
- `resumes/master_resume.md` — your resume
- `applications/` — all generated materials (resumes, cover letters)
- `jobs/` — search results and rejected jobs
- `tracking/` — application status and logs

The only files committed are the engine itself (`CLAUDE.md`), example templates, and generic platform knowledge. Your personal data never touches git.

## License

MIT
