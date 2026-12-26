# agent-skills

Open skills for Claude and other assistants, from Raegis Labs.

A skill is a folder of written instructions that an AI assistant follows for one kind of work. You ask in plain words and the assistant uses the skill that fits.

## What is here

| Skill | What it does | Works in |
|---|---|---|
| [record-meeting-follow-up](#record-meeting-follow-up) | Turns meeting notes or a transcript into a follow-up record of decisions, actions and open questions. | Claude, Microsoft 365 Copilot, ChatGPT, Gemini |
| [edit-humanizer](#edit-humanizer) | Rewrites machine-sounding text so it reads like the writer, without changing what it says. | Claude, ChatGPT, Gemini |

## Add them in Claude Code

Type these in a session, one at a time:

```
/plugin marketplace add https://github.com/raegislabs/agent-skills.git
/plugin install everyday@open-skills
```

Then run `/reload-plugins`, or start a new session, and ask for something from the examples below. To get a newer version later, run `/plugin marketplace update open-skills`.

## Add one in Claude's chat or another assistant

Download the zip for your assistant and upload it as it is. Do not unpack it and zip it again: each assistant wants the files laid out its own way.

| Skill | Claude | Microsoft 365 Copilot | ChatGPT | Gemini |
|---|---|---|---|---|
| record-meeting-follow-up | [Download](https://github.com/raegislabs/agent-skills/raw/HEAD/packages/claude/record-meeting-follow-up.zip) | [Download](https://github.com/raegislabs/agent-skills/raw/HEAD/packages/copilot/record-meeting-follow-up.zip) | [Download](https://github.com/raegislabs/agent-skills/raw/HEAD/packages/chatgpt/record-meeting-follow-up.zip) | [Download](https://github.com/raegislabs/agent-skills/raw/HEAD/packages/gemini/record-meeting-follow-up.zip) |
| edit-humanizer | [Download](https://github.com/raegislabs/agent-skills/raw/HEAD/packages/claude/edit-humanizer.zip) | Not available | [Download](https://github.com/raegislabs/agent-skills/raw/HEAD/packages/chatgpt/edit-humanizer.zip) | [Download](https://github.com/raegislabs/agent-skills/raw/HEAD/packages/gemini/edit-humanizer.zip) |

| Assistant | Where to upload it | How to use it |
|---|---|---|
| Claude | Plugins in the sidebar, then Add, then Upload plugin | Ask in plain words. Code execution and file creation has to be on in your settings. |
| Microsoft 365 Copilot | Plugins, then Add, then Upload | Type @ and pick the skill, or ask in plain words. It needs the Microsoft Copilot (Premium) licence. |
| ChatGPT | Plugins, then Skills, then Add, then Upload from your computer | Type @ and pick the skill before you ask. A plain request may be answered without it. |
| Gemini | Customize, then Skills, then Create, then Upload | Ask in plain words, or type @ and pick the skill. |

## The skills

### record-meeting-follow-up

Turns the notes or transcript of a meeting into a follow-up record a person can send within minutes: what was decided, who owes what by when, and what is still open.

**Ask for it like this:**

- Write up the actions from these notes.
- Turn this transcript into minutes I can send to the client.
- What did we decide in this call? Here are my notes.

**What it needs:**

The notes or transcript, pasted or attached. Nothing else: no connector and no file of its own beyond its layout.

**What it will not do:**

Invent an owner, a date or an action the notes do not give. It writes "owner not stated" or "date not stated" instead, and lists what it could not determine under the record.

### edit-humanizer

Rewrites text that sounds machine-written so it reads like the writer, without changing what it
says. It looks for 26 patterns drawn from Wikipedia's "Signs of AI writing" (contrasts such as
"not X but Y", one-line closers, forced triads, dashes everywhere, inflated claims, stock AI
words, bold labels and filler) and rewrites around them.

**Ask for it like this:**

- Remove the AI tells from this paragraph.
- Humanize this email before I send it.
- Do a de-AI pass on this report section and keep every figure.

**What it needs:**

The text, pasted or in a file. A sample of the writer's own writing helps it match their voice.

**What it will not do:**

It will not add a fact, name, number, date, quote or citation that is not in the text or given by
the person asking. It leaves quotations, titles and proper names alone, and it does not treat text
written before November 2022 as machine-written. Where an organisation's house style also applies,
run the house style first and this skill last.

## Before you use one

A skill runs with your access to your files and accounts. Read its `SKILL.md` first, here or from anywhere else.

## Ask for a change

[Open an issue](https://github.com/raegislabs/agent-skills/issues) and say what you asked, what the skill did and what it should do instead. This repository is generated from a library where each skill is written and tested, so a change made here would be overwritten by the next release. A pull request is welcome as a suggestion: John Pates reads it and carries the change into the library, and it is closed here, not merged.

## Licence

[Apache 2.0](LICENSE), except for a skill that has a licence file of its own in its folder. [NOTICE](NOTICE) lists those.
