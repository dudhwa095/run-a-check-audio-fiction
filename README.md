# "Run a check": a review skill for audio fiction

This folder is a shareable copy of a review tool built with Claude for *Generative Magic*, an audio-first fantasy series on Pocket FM ([listen here](https://pocketfm.com/show/75bdac6b69d600c3ce6de2bddc3cf87f134d7bd7)). Episodes are written as prose and narrated by a single text-to-speech (TTS) voice. Personal details of the original setup (accounts, repository, pull requests, branches, version numbers) have been removed, and the parts you need to change are marked with placeholders like `{{AUTHOR}}`. The series' own story bible isn't included; blank templates for each document are.

You don't need to know much about AI to use it. The easiest route is the next section.

## The quickest way to set it up

1. [Download the ZIP](https://github.com/Laird18433/run-a-check-audio-fiction/archive/refs/heads/main.zip) from GitHub. Keep it zipped for step 2.
2. Start a new chat with Claude, attach the zip, and paste this message:

```
Someone shared this "run a check" review skill with me. It was built for
their audio-fiction series, with their details replaced by {{PLACEHOLDERS}}.
Please open the zip and read README.md first, then the other files. Then help
me set it up for my own writing: ask me about my project one question at a
time, help me fill in the document templates I need (starting with the short
versions the README describes), fill in the placeholders, and give me the
finished skill as a zip I can upload to Claude. Explain each step in plain
language, and tell me exactly where to click.
```

3. If Claude says it can't open the zip, unzip it on your computer and attach the files instead (start with README.md and everything in `run-a-check/`).

Claude will interview you, adapt the files and walk you through installing the skill. Custom skills are uploaded to Claude as a zip of the skill's folder, with `SKILL.md` inside it; the app's menus change over time, so Anthropic's help articles have the current steps: [How to create custom skills](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) and [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## What the skill does

You ask Claude to "run a check" on an episode (or chapter). Claude reads it five separate times, each time as a different reviewer:

1. **TTS narration:** will a listener hearing one neutral voice always know who is speaking, what is happening, and where?
2. **Cinematic prose:** is the key moment of each scene shown step by step, in connected sentences, rather than summarized?
3. **Emotional depth and character truth:** are reactions earned and true to each character?
4. **Story purpose:** does every beat move the story, and does the ending land?
5. **Canon and continuity:** does anything contradict the series bible or earlier episodes, or invent facts?

It also runs a small script that catches mechanical narration problems automatically (speaker tags after a quote, em dashes, digits, italics, choppy short sentences and more).

You get back **one ranked list of suggestions**, each showing the current words, a minimal suggested change and the reason. **It never rewrites your episode.** You decide what changes. That rule is the heart of the design: the author stays the author.

## What's in this folder

| File | What it is |
| --- | --- |
| `README.md` | This guide. |
| `run-a-check/SKILL.md` | The procedure Claude follows. This is "the skill". |
| `run-a-check/references/tts-rules.md` | Narration rules for a single TTS voice, with the problems that were actually heard in renders. |
| `run-a-check/references/examples.md` | A **template** for your own before-and-after examples. You fill in yours. |
| `run-a-check/references/examples-sample.md` | The real, approved examples file from *Generative Magic*, as a model of a finished one. Read it to see the standard; don't judge your own episodes against it. |
| `run-a-check/scripts/check_tts.py` | The automatic checker (Python 3; reads .docx, .md or .txt). Claude can run it for you where it has a place to run code. |
| `templates/` | Blank templates for the source documents below: episode map, series premise, character card, world rules, relationship trajectories, season outline, episode brief, project instructions, workflow, review handoff and canon change. These aren't part of the skill; they're what the skill reads. |

## The source documents the skill relies on

The skill compares each episode against a set of documents the author keeps up to date. Without them it can still check narration and prose, but it can't check canon, continuity or your intentions. You don't need all of these on day one; the "start with" column says what's enough, and `templates/` has a blank for each.

| Document | What it accomplishes | Start with |
| --- | --- | --- |
| **Source of truth** (one place where everything lives) | Ends arguments about which version is current. In the original, a private GitHub repository: only its latest main version counts, and drafts in progress don't count as canon. | One folder, or a Claude Project's knowledge files. Say in writing that nothing outside it counts. |
| **Episode map** | One table of every episode's number, exact title and status (published or not). Numbers and titles come only from here, never from file names, which drift. Published episodes get "awareness only" findings, since fixing a released episode costs an edit. | A three-column table: number, title, status. |
| **Approved manuscripts** | The finished, approved text of each episode. Reviewers read the episodes before and after the one being checked, and fact-check every callback against the original. | The episodes you have, one file each. |
| **Series bible** | The canon: separate documents for the premise, principal and supporting characters, the magic or world rules, relationships, institutions, geography, approved names and similar. The canon reviewer checks every detail against it. | One page per main character plus one page of world rules. |
| **Season or arc outlines** | Where the story is going and what each stretch of episodes must achieve, so a check judges an episode against its approved purpose. | A paragraph per arc. |
| **Episode brief** (a template filled in for each new episode) | Records the episode's purpose, required and optional beats, point of view, continuity constraints, open questions and word target before drafting starts. | The fields in a short list; Claude can draft it from a conversation. |
| **Project instructions** | Standing rules for every session: the audio-first standard, craft standards, a review checklist, and a **settled-decisions section** recording creative choices the author has made deliberately, so no reviewer keeps re-flagging them. | A page of your rules. Add settled decisions as you make them. |
| **Workflow notes** | Who does what and how work is handed off (drafting, review, approval, publishing). | A few lines; see the next section. |
| **Platform rules** | The publishing platform's content requirements (for example on violence and intimacy) and any contest rules. | Links to, or copies of, the official pages. |
| **Examples file** (`references/examples.md`) | Your own taste, written down: before-and-after pairs and rulings. Over time this does more than anything else to make the checks useful. | Two or three pairs from your own revisions. |
| **TTS rules** (`references/tts-rules.md`) | What your narration voice gets wrong, and the fix for each. | The file as shared; add what you hear. |

## How the original project works (two AIs and an author)

- **The author** decides everything that matters: what is canon, what changes, what gets published.
- **ChatGPT** plans: it keeps the series bible, writes each episode brief, and reviews Claude's drafts.
- **Claude** drafts and revises episodes from the brief and the author's direction, and runs this check.
- **Sherpa** gives an independent final review before publication.
- Everything lives in one private GitHub repository. Each episode is drafted on its own branch and handed off for review as a pull request; approved changes go back into that same pull request, and only the author approves a merge.
- At the end of each check, Claude writes a short, paste-ready message for ChatGPT so the author can pass the result along without retyping it.

## Doing it with Claude only

Nothing in the skill requires ChatGPT or GitHub. With Claude alone:

- Keep your source documents in one place Claude can read, such as a Claude Project's files.
- Use one conversation (or project) to plan and keep the bible, and run checks in another, so the planning conversation can still question the drafts.
- Replace `{{HANDOFF_STEP}}` with nothing, or with a short summary for your own notes.
- Replace "pull request" with whatever you use to keep versions apart. The minimum is: name each draft version (for example "Episode 3, draft 2") and never overwrite an approved one.

## Placeholders to fill in

Claude can do this with you. Each placeholder, and what the original used:

| Placeholder | Meaning | In the original |
| --- | --- | --- |
| `{{SERIES_NAME}}` | Your series' name. | Generative Magic |
| `{{AUTHOR}}` | Who makes the decisions (you). | The author's first name. |
| `{{SKILL_FOLDER}}` | Where the skill's files live. | A `skills/run-a-check/` folder in the repository. |
| `{{SOURCE_OF_TRUTH}}` | The one place canon lives. | The main branch of a private GitHub repository. |
| `{{EPISODE_MAP}}` | The episode map file. | `planning/episode-map.md` |
| `{{FILE_NAME_FORMAT}}` | How episode files are named. | `Episode NN - Title.md`: a two-digit number, then the exact title from the episode map. |
| `{{PLATFORM_RULES}}` | The platform's content rules. | A folder with Pocket FM's official contest and content guides. |
| `{{PROJECT_INSTRUCTIONS}}` | Your standing rules, including settled decisions. | `architecture/project-instructions.md` |
| `{{WORD_RANGE}}` | Target length. | 1,500 to 2,500 words, 2,500 as the ceiling. |
| `{{LOCKED_EPISODES_RULE}}` | Any episode never to be checked unless you ask. Delete if none. | The premiere: checked only on explicit request, and then for awareness only. |
| `{{SERIES_SPECIFIC_CINEMATIC_RULES}}` | Any rule about how something in your world must be shown. Delete if none. | How one character's power is shown on the page. |
| `{{SERIES_CANON_RULES}}` | Fixed facts drafts tend to get wrong. | Setting facts, the series' central theme, how the sacred is referred to, and a name's spelling. |
| `{{SOUND_ALIKE_NAMES}}` (in `tts-rules.md`) | Character names that sound alike when heard. | Two names that share a scene. |
| `{{HANDOFF_STEP}}` | What to do after the list. Delete if none. | "End with a paste-ready message for ChatGPT in one code box: what was checked, the version, the findings, decisions still with the author, and any suggested next step labelled as a proposal." |

## What the original author learned

- **Findings, not rewrites.** Ask for suggestions, and approve each one yourself. Tell Claude to apply only what you approved, and never to change a paragraph you've already approved without asking.
- **Write your rulings down.** Every "don't flag this again" goes into the examples or settled decisions, with the date and exactly how far it applies (this episode, this line, or always).
- **No guesses.** Ask Claude to name its basis for every claim (a file, a passage, your own words), and to say "I don't know" rather than fill a gap.
- **Count with code.** Word counts are measured, not estimated.
- **Five separate reads.** When all five lenses are done in one read, the narration problems crowd out everything else. The skill requires a coverage note from each lens for that reason.
- **Audio predictions are only predictions.** Until you hear a render, a narration finding is a prediction. When you hear a real problem, add it to `tts-rules.md`.
