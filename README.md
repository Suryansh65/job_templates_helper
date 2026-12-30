# Give Me Weapons 🗡️

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

**A Claude skill that turns any job description into a full set of tailored job-application materials in one go.**

Paste a job description, say **"Give me weapons"**, pick what you need, and get:

- ✅ An ATS-friendly, one-page **resume** tailored to that job
- ✅ A short, human **cover letter**
- ✅ **LinkedIn DM templates** (one asking an employee for a referral, one for HR/recruiters)
- ✅ A ready-to-send **application email**
- ✅ Anything else you ask for: application form answers, a comment on the job post, a WhatsApp message...

Everything is built **only from your real profile**, so nothing is made up.

---

## How it works

```
You:    Give me weapons
        [paste the job description or attach a screenshot of the job post]

Claude: Which weapons do you need for Acme - Frontend Engineer?
        [ ] Resume  [ ] Cover letter  [ ] LinkedIn cold DM  [ ] Email template  [ ] Other

You:    Resume, LinkedIn cold DM, Email template

Claude: (generates all three in one reply, plus a short note on skill gaps and which file to attach)
```

One question, one answer, everything delivered together. No back-and-forth for each item.

---

## Setup (5 minutes)

### Step 1: Download the skill
Click the green **Code** button on this page → **Download ZIP**, then unzip it.
You only need the `give-me-weapons` folder.

### Step 2: Fill in your profile
Open `give-me-weapons/profile.md` in any text editor and replace everything in `[brackets]` with your real details: contact info, experience, projects, skills and achievements.

Tips:
- Write achievements as **problem → what you did → result**, with real numbers when you have them.
- Put skills you only used in side projects under "Working knowledge / projects only".
- Use the **"Words to avoid"** list for keywords that make recruiters match you to the wrong jobs.

> Don't want to fill it by hand? Skip this step. The first time you use the skill, paste your resume into the chat and ask Claude to fill in `profile.md` for you.

### Step 3: Add the skill to Claude

**Option A: Claude app (claude.ai, desktop or web)**
1. Zip the `give-me-weapons` folder (right-click → Compress / Send to → Compressed folder).
2. In Claude, go to **Settings → Capabilities → Skills** (on some plans, **Customize → Skills**).
3. Click **Upload skill** and choose your zip file.
4. Make sure the skill is switched **on**.

**Option B: Claude Code**
Copy the folder into your skills directory:
```bash
cp -r give-me-weapons ~/.claude/skills/
```

> Menu names in the Claude app can change over time. If you can't find Skills, search "skills" in Claude's help centre.

---

## How to use it

1. Find a job you want to apply for.
2. Start a chat with Claude and type **Give me weapons**, then paste the job description (or attach a screenshot of the job post).
3. Tick the items you want.
4. Review what Claude gives you, fill any `[placeholders]` like the recruiter's name, and send.

**Example prompts**
- `Give me weapons` + pasted JD
- `/give-me-weapons` + screenshot of a LinkedIn job post
- `Give me weapons` + JD, then choose **Other** and type `Answers for the application form questions: ...`

---

## What makes it useful

| Feature | Why it matters |
|---|---|
| Asks only once | Pick everything you need in one multi-select question |
| Tailored per job | Summary, skill order and bullets change to match each JD |
| Honest by design | Never invents skills. Gaps are listed so you can prepare |
| Consistent | Same experience numbers everywhere (resume, DMs, forms) |
| Short messages | DMs and emails use skimmable bullet snapshots that recruiters actually read |
| Scam check | Flags red signs like fees, vague "opportunities" or personal Gmail "consultants" |

---

## Tips for better results

- **Keep `profile.md` updated** whenever you finish a project or change jobs.
- **Give the job link or ID** so it lands in your messages automatically.
- **Read before sending.** Claude does the heavy lifting, but you know your story best.
- **Use referrals.** The employee-referral DM usually gets better responses than cold applications.

---

## Folder structure

```
LICENSE          # MIT open-source license
README.md        # This guide
give-me-weapons/
├── SKILL.md     # Instructions Claude follows (you don't need to edit this)
└── profile.md   # Your details (fill this in)
```

---

## Privacy

Your `profile.md` contains personal details. **Don't push your filled-in profile to a public repo.** Keep your filled copy only on your computer and in your Claude skill upload.

---

## Contributing

This project is open source. Ideas and improvements are welcome: open an issue or a pull request.

## License

Released under the [MIT License](LICENSE). You're free to use, change and share it. Just keep the license notice.

Made by [Suryansh Agrawal](https://github.com/Suryansh65), who built this during his own job search. Good luck with yours! 🚀
