# Job application filler: a skill for Claude

Give Claude a job link. It reads the ad, tailors your CV, fills in the application form with your details, and drafts a message to the recruiter. **You check everything and press Submit yourself.**

## What it does

- Reads the job ad and tells you how well you match and what is missing
- Makes a version of your CV for that job, using only facts from your own CV
- Fills in the online form and attaches the CV
- Finds the right recruiter and drafts a short email and a LinkedIn note
- Keeps track of your applications and follow-up dates

## What it never does

- Submit an application or send a message
- Invent experience, skills or numbers
- Type passwords or create accounts

## Your data stays with you

This repository contains instructions only. Your name, address, salary and other details go into a file called `my-job-profile.md`, which stays on your own computer. Claude reads it when you apply for a job.

**Never commit your profile or your CV to a public repository.** The `.gitignore` in this repository blocks the usual file names, but check before you push.

## Install

**In the Claude app**

1. Download this repository (Code, then Download ZIP) and unzip it.
2. Zip only the `job-application-filler` folder.
3. Upload that zip file as a skill, as described in [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude). If you use Claude at work, your organization may limit this.

**In Claude Code**

```bash
git clone https://github.com/bansalharvard/job-application-filler-skill.git
mkdir -p ~/.claude/skills
cp -r job-application-filler-skill/job-application-filler ~/.claude/skills/
```

## First use

Attach your CV and write:

> Set up my job profile

Claude fills in what it can from your CV and asks you for the rest. After that, send it a job link:

> Apply for this job: https://example.com/jobs/123

## What to connect

| Tool | Needed for | Without it |
|---|---|---|
| Claude in Chrome | Filling in forms and attaching files | Claude gives you the answers to paste |
| Email, such as Gmail | Drafts, and checking earlier applications | Claude writes the message in the chat |
| Notion or a spreadsheet | Tracking applications | Claude lists the status in the chat |
| A contact finder, such as Hunter | Recruiter email addresses | Claude uses contacts published by the company |

Everyone uses their own accounts. Nothing is shared between users.

## Good to know

- Check every answer before you submit. Claude can make mistakes.
- Some job sites do not allow automated tools. Follow the rules of the site you use.
- Contact recruiters one at a time about a real application, not in bulk.

This is a community project and is not made or endorsed by Anthropic.

## Licence

MIT. See [LICENSE](LICENSE).
