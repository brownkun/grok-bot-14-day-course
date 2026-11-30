# Learn Grok Bot

A 14-day, five-minutes-a-day course on working well with Grok Bot, packaged as a skill your own bot can teach you. Each day covers one habit: onboarding a bot like a new hire, brain dumps, goals vs process, connectors, skills, routines, managing many bots, building trust, turning mistakes into checks, and keeping your taste. An optional week 3 adds four short lessons from other people on the Grok Bot team. Lessons include quizzes, myth vs fact, and badges, and your bot tailors the examples to your own work.

Created by Charlie Sheng ([@brownkuns](https://x.com/brownkuns) on X, [GitHub](https://github.com/brownkun)) as a fan-made, unofficial study guide. It is built from Lauren Tan's public posts, plus public posts and official guides from other Grok Bot team members: Matt Palmer, Lingxi Li, John Bai, Kevin Niparko, Josh Kim, and Sam Sokolin. All quotes link to the originals.

Sources for the 14-day core: Lauren Tan's (@poteto) X posts (Oct–Nov 2026), her X article *Automate Anything with Grok Bot*, and her AI Engineer CODE 2026 talk *All Code Is Slop (Except Mine)*. Week 3 sources are linked in each lesson.

## The idea

This course is for you to learn, not for your bot. Don't hand the lessons to your bot and ask for a summary. Read each one yourself, try the five-minute challenge, and change how you work. Your bot is the teacher here, not the student.

Every course is different. Your bot knows your work, your tools, and your other bots, so it rewrites the examples and challenges around them. Two people can take the same 14 days and get two different courses.

## What's in here

| File | What it is |
|---|---|
| `SKILL.md` | Tells your bot how to run the course: pacing, progress tracking, lesson format, rules |
| `lessons.md` | All 14 core lessons, an optional week 3 from the Grok Bot team, an optional week 4 of pstack skills, and the course wrap, with every quote linked |
| `prompt.txt` | A one-paragraph prompt you can paste into your bot to install and start |

## Install

Save both files in one skill folder named `grok-bot-course`, with `SKILL.md` as the skill file and `lessons.md` beside it. The course will not work if only `SKILL.md` is saved.

If you already installed this skill in a folder named `grok-bot-course-lauren-tan`, that still works. New installs should use `grok-bot-course`.

**Easiest:** paste the contents of `prompt.txt` into your Grok Bot.

**Or tell your bot:** "Install the skill from https://github.com/brownkun/grok-bot-14-day-course. Save both files in one skill folder named `grok-bot-course`, with `SKILL.md` as the skill file and `lessons.md` beside it. The course will not work if only `SKILL.md` is saved."

**Or by hand:** download `SKILL.md` and `lessons.md` into that folder.

Several lessons use pstack skills (`/in-your-own-words`, `/reframe`, `/sharpen`, `/ketchup`, `/bro`, `/correct`, `/automate-me`, `/poteto-help`). If you don't have pstack yet, ask your bot to help you install it: [github.com/cursor/plugins/tree/main/pstack](https://github.com/cursor/plugins/tree/main/pstack).

## Start

Say: **"start the Grok Bot course"**

Then "next lesson" whenever you're ready. Your bot will offer to send one lesson a day, but only sets that up if you say yes.

After Day 14 it will offer an optional week 3 from the Grok Bot team. After that, an optional week 4 of installed pstack skills.

## Credits

The 14-day core is built from Lauren Tan's ([@poteto](https://x.com/poteto)) public posts, article, and talk. Week 3 and the short team notes in the core days come from Matt Palmer ([@mattyp](https://x.com/mattyp)), Lingxi Li ([@lingxi](https://x.com/lingxi)), John Bai ([@johnbai](https://x.com/johnbai)), Kevin Niparko ([@n2parko](https://x.com/n2parko)), Josh Kim ([@joshkim](https://x.com/joshkim)), and Sam Sokolin ([@SamSokolin](https://x.com/SamSokolin)). Go read the originals; the links are in every lesson. Dr Eggbot, the bot designer Lauren recommends throughout, is [here](https://x.ai/bot/_jOdbfkB16zxu7MRcmReE).

## Changelog

- **30 Nov 2026:** Added a short "From the team" note to Days 2, 9, 11, 12, 13, and 14. Added an optional week 3 with four lessons from official Grok Bot team guides and posts: Write the Rules in Plain Language, Invite the Bot to the Meeting, Keep an Experiments Bot, and Templates Are a Recipe. Moved the old pstack skill extras to optional week 4. Updated the title and credit line so the course is no longer described as Lauren-only. The skill folder is now `grok-bot-course`. The old name `grok-bot-course-lauren-tan` still works if you already installed it.
