---
name: give-me-weapons
description: Use when the user says "Give me weapons" with a job description (pasted text, file or screenshot of a job post). Ask once which application materials they need, then generate all of them together, tailored to the JD and based only on the user's real profile.
---

# Give me weapons

Turns one job description into a full set of tailored job-application materials in a single reply.

**Trigger:** the user's message says "Give me weapons" (any casing, also `/give-me-weapons`) and includes a job description: pasted text, an attached file, a link, or a screenshot of a job post.

## Step 0: Load the candidate's profile

1. Read `profile.md` in this skill's folder. It holds the candidate's real details: contact info, experience, projects, skills, achievements, preferences and words to avoid.
2. If `profile.md` is missing, still has placeholder text like `[Your Name]`, or lacks something the JD needs, ask the user to paste their resume or fill the gaps. Offer to fill `profile.md` for them from what they paste. Never guess missing facts.

## Step 1: Read the JD, then ask once

Read the JD first and pick out: company, role title, job link or ID, recruiter name or email, location, work mode, years of experience, must-have and nice-to-have skills.

Then ask **one** multi-select question (use a multiple-choice question tool if your app has one, otherwise ask in plain text):

> Which weapons do you need for **<Company> - <Role>**?
> - Resume
> - Cover letter
> - LinkedIn cold DM template
> - Email template
> - Other (the user types it, e.g. form answers, post comment, WhatsApp message)

Ask nothing else. If the job link, recruiter name or email is missing, use placeholders like `[Job Link]` and `[Name]` and remind the user to fill them.

## Step 2: Generate everything selected, in one reply

Produce every selected item without asking item by item.

### Resume
- ATS-friendly, **one page**, simple single-column layout, standard headings (Summary, Skills, Experience, Projects, Education).
- Deliver it as a file (PDF or DOCX) if your app can create files; otherwise give clean text the user can paste into their template.
- Tailor to the JD: a title line that matches the role, a 2-line summary using the JD's key words, skills reordered so the JD's must-haves come first, and bullets that show the most relevant work first.
- Bullets follow problem → action → impact, in natural sentences (no "Problem:" / "Impact:" labels). Use real numbers from the profile only.
- Check before sending: one page, no orphaned one-word lines, no words from the profile's "avoid" list.

### Cover letter
- Header (name, contact details, date), greeting, 3-5 short paragraphs, closing.
- Open with why this company or role, map 2-3 real achievements to the JD, mention gaps honestly if they are big, close with availability.
- Human tone, no clichés, under one page.

### LinkedIn cold DM template
Two variants:
1. **Employee referral** - asks for a referral politely.
2. **HR / Recruiter** - says the user applied and asks to be considered.

Each: greeting, one-line ask with role name and job link or ID, a "Quick snapshot" of 4-6 **very short** bullets (experience, stack, one metric, availability), "Resume attached", sign-off with contact details.

### Email template
- Subject line: `<Role> | <Availability, e.g. Immediate Joiner> | <Location> - <Name>`, or exactly the subject the job post asks for.
- Addressed to the email or person in the post if there is one.
- Short intro, quick-snapshot bullets, any details the post asks for (current CTC, expected CTC, notice period, location), "Resume attached", contact details.

### Other
Whatever the user typed: application form answers (respect character limits), a comment on the job post, a WhatsApp message, and so on.

## Finish with a short note
- Which resume file to attach.
- Honest gaps between the profile and the JD, and how to prepare for them.
- Red flags, if any (see below).

## Rules
- **Never invent experience.** Use only what is in `profile.md` or what the user tells you in the chat. If the JD asks for a skill the user lacks, leave it off and mention it as a gap.
- Keep project-only skills labelled as projects. Don't present them as work experience.
- Keep experience numbers identical everywhere (resume, messages, forms).
- Never use the words in the profile's "avoid" list.
- Keep every message short, skimmable and human.
- **Flag scam signs:** fees of any kind, personal Gmail addresses for "consultants" with no company or job named, vague "potential opportunities", fake-looking job IDs, requests for Aadhaar/PAN/bank details before an offer.
