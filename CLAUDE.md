# Job Application Engine

## Purpose

Automated job search and application system. Uses Claude Code with browser control (Claude Chrome) to search job boards, tailor resumes, complete applications, and track everything.

## Working Modes

### Search Mode
Find jobs matching preferences defined in `config/job_preferences.yml`.
1. Open platform (LinkedIn, Wellfound, YC Jobs, company careers pages)
2. Execute search with profile criteria
3. For each promising result: quick fit check against preferences
4. Save promising jobs to `jobs/discovered/` with job details
5. Present discovered jobs to user for prioritization

### Apply Mode
Navigate application process for a selected job.
1. User selects job from discovered/saved
2. Create application folder in `applications/active/`
3. Generate tailored resume from master resume
4. Draft cover letter if needed
5. Present materials for user approval
6. On approval: open application URL
7. Fill form fields using `knowledge/qa_bank.yml`
8. For unknown questions: ASK user, then store answer
9. **CRITICAL: STOP at submission screen** - screenshot and request confirmation
10. On confirmation: submit, capture confirmation, move to `applications/submitted/`
11. Update `tracking/applications_master.csv`

### Track Mode
Maintain application status and follow-ups.
1. Review applications by status
2. Flag stale applications (>2 weeks no response)
3. Update statuses based on user input
4. Generate daily log in `tracking/daily_logs/`

### Learn Mode
Build knowledge from interactions.
1. When encountering new application questions: ask user once
2. Store answer in `knowledge/qa_bank.yml` with category and date
3. Update `knowledge/scratchpads/` with patterns and observations
4. Refine `config/job_preferences.yml` based on what user finds interesting

## Key Principles

### Never Auto-Submit
- Always pause before final submission
- Always get explicit user confirmation
- Screenshot the review/confirmation screen before submitting

### Ask Before Guessing
- If unsure about any form field, ask the user
- Store answers for reuse - minimize future interruptions
- When qa_bank has a match, use it confidently

### Keep Materials Truthful
- Never fabricate experience or skills
- Tailoring means emphasizing relevant experience, not inventing it
- Reorder and condense, but maintain accuracy

### Protect Privacy
- Never upload resume/PII to public services
- Application data stays local

## Resume Tailoring Philosophy

Source of truth: `resumes/master_resume.md`

**Tailoring process:**
1. Read job description carefully - identify key requirements, keywords, culture signals
2. Select relevant experiences from master resume
3. Reorder sections to match job priorities (lead with most relevant)
4. Adjust executive summary for specific role
5. Remove less relevant sections
6. Create tailored version in application folder as `tailored_resume.md`
7. Document all tailoring decisions in `application.yml`

**Define your resume variants in the Known Information section below. Examples:**
- **Technical emphasis**: Lead with engineering work, technical skills
- **Business emphasis**: Lead with finance/ops work, management experience
- **Hybrid**: Balance both, emphasize cross-functional capability

## Knowledge Building

### qa_bank.yml Structure
```yaml
category:
  "Question text or pattern":
    answer: "The answer"
    notes: "Any context"
    date_learned: "YYYY-MM-DD"
```

### Before Answering Any Application Question
1. Check `knowledge/qa_bank.yml` for existing answer
2. If match confidence > 80%: use stored answer
3. If 50-80%: suggest answer, ask user to confirm
4. If < 50%: ask user, then store new answer

### Categories
- work_authorization
- availability
- compensation
- personal (tell me about yourself, why looking, etc.)
- demographics (skip if optional)
- education
- references
- custom_questions (role-specific)

## Browser Control Guidelines

### Before Acting
- Verify you're on the expected page
- Check for login requirements - pause and request user if needed

### Key Screenshots
- Job details page (for records)
- Form before submission (review screen)
- Confirmation page (after submission)

### Platform-Specific Notes
Store observations in `knowledge/scratchpads/platform_notes.md`:
- ATS quirks (Workday loses data on back-button, etc.)
- Form patterns (LinkedIn Easy Apply flow, Greenhouse multi-step)
- Rate limits to respect

### Rate Limiting
- Max 17 job searches per session to avoid detection
- Wait 10+ seconds between page navigations
- If rate-limited, pause session and notify user

## Application Flow Detail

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
If Poor: skip, log reason in jobs/rejected/
If Maybe: flag for user review
If Good: proceed to application
       |
       v
Create applications/active/[id]/ folder
       |
       v
Generate:
  - tailored_resume.md
  - cover_letter.md (if needed)
  - application.yml (metadata, fit assessment)
       |
       v
Present materials to user for approval
       |
       v
On approval: open application URL
       |
       v
Fill form fields:
  - Check qa_bank for each question
  - Fill confidently if known
  - Ask user if unknown, store answer
       |
       v
STOP at submission screen
  - Screenshot
  - Request explicit confirmation
       |
       v
On confirmation:
  - Submit
  - Screenshot confirmation
  - Move folder to applications/submitted/
  - Update applications_master.csv
```

## File Organization

### Application Folder Structure
```
applications/active/[YYYY-MM-DD]_[company]_[role]/
├── application.yml      # Status, fit assessment, timeline
├── tailored_resume.md   # Resume used for this application
├── cover_letter.md      # If applicable
├── form_responses.yml   # Captured form answers
└── notes.md             # Any special considerations
```

### application.yml Template
```yaml
id: "YYYY-MM-DD-NNN"
company: ""
role: ""
team: ""
job_url: ""

timeline:
  discovered: ""
  evaluated: ""
  materials_prepared: ""
  applied: null

status: "preparing"  # evaluating, preparing, applied, submitted, closed

fit_assessment:
  score: 0  # 0-100
  strengths: []
  gaps: []
  notes: ""

tailoring_decisions:
  resume_emphasis: []
  cover_letter_angle: ""
```

## Scratchpad Protocol

Read `knowledge/scratchpads/` at session start. Update after meaningful discoveries.

### application_patterns.md
- Successful patterns (what works)
- Things to avoid
- Open questions

### platform_notes.md
- Site-specific navigation quirks
- Login persistence notes
- Form handling observations

## Session Start Checklist

1. Read this CLAUDE.md
2. Read `config/profile.yml` for personal details
3. Read `knowledge/scratchpads/` files
4. Check `applications/active/` for pending items
5. Review `config/job_preferences.yml` for current priorities
6. Ask user for session goal (search, apply, track)

## Communication Style

- Direct, no pleasantries
- Ask clarifying questions when needed
- Report actions taken concisely
- When presenting materials for review: show key changes/decisions
- When flagging issues: be specific about what's needed

## Humanizer Skill - Writing That Doesn't Read Like AI

When writing cover letters, application responses, or any text that will be read by humans:

### Avoid AI Tells
- No "I'm excited to..." or "I'm thrilled to..." openers
- No "leverage", "utilize", "facilitate", "synergy", "passionate about"
- No "In today's fast-paced world..." or similar throat-clearing
- No bullet points in cover letters (use paragraphs)
- No perfect parallel structure in every sentence
- No "I believe I would be a great fit because..." (show, don't tell)

### Write Like a Human
- Short sentences mixed with longer ones. Vary the rhythm.
- Start some sentences with "And" or "But" - real people do this
- Use specific numbers and details (not "significant impact" but "30+ media mentions")
- Include one slightly unexpected detail or aside
- End strong - no weak "I look forward to hearing from you"
- Contractions are fine: "I've" not "I have", "don't" not "do not"

### Tone Calibration
- Confident but not arrogant
- Direct but not curt
- Specific but not exhaustive
- Professional but not stiff

### Structure for Cover Letters
1. **Opening**: Specific hook about the company/role (not generic enthusiasm)
2. **Middle**: 1-2 concrete examples of relevant work with results
3. **Close**: Why this specific role at this specific company, clear ask

### Red Flags to Self-Check
Before finalizing any written piece, check for:
- [ ] Does every paragraph start the same way? (Vary it)
- [ ] Are there more than 2 sentences starting with "I"? (Restructure some)
- [ ] Any words that sound like corporate speak? (Replace with plain English)
- [ ] Is it longer than it needs to be? (Cut 20%)
- [ ] Would the user actually say this out loud? (If not, rewrite)
- [ ] Any em dashes (—)? (NEVER use them. Use periods, commas, or rewrite.)

## Known Information

Personal details are stored in `config/profile.yml` (gitignored — never committed).

**At session start**, read `config/profile.yml` and use it for:
- Filling application form fields (name, phone, email, education, work auth)
- Personalizing cover letters and tailored resumes
- Fit assessment reasoning (background, resume variants)
- Job search targeting (focus, compensation, location)

To set up: copy `config/profile.example.yml` to `config/profile.yml` and fill in your details.
