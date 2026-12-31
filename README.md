# Learning Skills for AI Agents

![Learning Skills](assets/hero.png)

Two skills that help you keep up and learn. One turns a week of AI and marketing news into a two-minute read. The other teaches you a topic over several sessions, with lessons and quizzes.

Put together by [Anjalee Perera](https://www.linkedin.com/in/anjaleeperera/), an aspiring marketing engineer in Auckland, New Zealand. I designed the digest, and Claude wrote its code. Teach is by Matt Pocock.

**Suggestions welcome!** Have a fix or an idea? [Open a pull request](#contributing).

Have a problem or a question? [Open an issue](https://github.com/anjaleeperera/learning-skills/issues).

## What are Skills?

Skills are text files that teach an AI agent how to do one job: the steps, the rules and the checks. Add one to Claude, ask for the job in normal words, and it follows the skill.

## How Skills Work Together

The digest shows you what is worth knowing. Teach helps you learn it properly.

<pre align="center">
┌───────────────────────┐          ┌───────────────────────┐
│  marketing-ai-digest  │          │         teach         │
├───────────────────────┤          ├───────────────────────┤
│ news, podcasts and    │   pick   │ your reason for       │
│ NZ startups           │ a topic  │ learning              │
│          ↓            │ ───────▶ │          ↓            │
│ one Google Doc tab    │          │ lesson, quiz,         │
│ and an email          │          │ progress notes        │
└───────────────────────┘          └───────────────────────┘
</pre>

For example, the digest mentions a new analytics feature, and you ask Teach for a lesson on it.

## Available Skills

<table>
<tr>
<td width="50%" valign="top">
<a href="skills/marketing-ai-digest/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/marketing-ai-digest-dark.png"><img src="assets/marketing-ai-digest-light.png" alt="Marketing & AI Digest" width="100%"></picture></a>
<p><a href="skills/marketing-ai-digest/SKILL.md"><b>Marketing & AI Digest</b></a><br>Turns the week's AI and marketing news, New Zealand startup news and podcasts into one Google Doc tab and an email.</p>
</td>
<td width="50%" valign="top">
<a href="skills/teach/SKILL.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/teach-dark.png"><img src="assets/teach-light.png" alt="Teach" width="100%"></picture></a>
<p><a href="skills/teach/SKILL.md"><b>Teach</b></a><br>Teaches one topic over many sessions and adjusts to what you already know. Made by <a href="https://github.com/mattpocock/skills">Matt Pocock</a>.</p>
</td>
</tr>
</table>

## Installation

### Option 1: Upload to the Claude App (No Coding)

1. Click the green **Code** button, choose **Download ZIP**, and unzip it.
2. Open the `skills` folder and pick a skill.
3. Replace every `{{PLACEHOLDER}}` in the skill's `SKILL.md` with your own details. [What You Need](#what-you-need) lists them.
4. Zip that one folder and upload it to Claude as a skill.

### Option 2: CLI Install

Use [npx skills](https://github.com/vercel-labs/skills) if you work in Claude Code or another coding agent:

```bash
# Install all skills
npx skills add anjaleeperera/learning-skills

# Install specific skills
npx skills add anjaleeperera/learning-skills --skill marketing-ai-digest teach

# List available skills
npx skills add anjaleeperera/learning-skills --list
```

Then replace the `{{PLACEHOLDER}}` values in each skill you installed.

### Option 3: Clone and Copy

```bash
git clone https://github.com/anjaleeperera/learning-skills.git
mkdir -p .claude/skills
cp -r learning-skills/skills/* .claude/skills/
```

### Option 4: Fork and Customise

Fork this repo, change the skills to suit you, and install from your fork.

## What You Need

A Claude plan that supports skills, and these details for the skill you pick:

| Skill | Fill in | Connect |
|---|---|---|
| `marketing-ai-digest` | Your email, an empty Google Doc, your list of sources | Composio with Google Docs, Firecrawl, Gmail |
| `teach` | Nothing | Nothing. Works best in Claude Code, where your lessons stay in a folder |

## Usage

Ask for the job in normal words:

```
"Run my marketing digest"
→ Uses marketing-ai-digest

"What happened with Google Search last week?"
→ Uses marketing-ai-digest

"/teach SQL for marketing"
→ Uses teach
```

You can also call a skill directly, for example `/marketing-ai-digest`.

## Skill Categories

### Keep Up
- `marketing-ai-digest` - Weekly AI, marketing and NZ startup news

### Go Deeper
- `teach` - Lessons, quizzes and progress notes on any topic

## Design Choices

- **Six to twelve stories a week.** A long digest doesn't get read.
- **Clear next steps.** When a story calls for action, the digest gives you one.
- **Real numbers only.** Charts use figures from the source, never estimates.

## What Has Been Tested

My own versions run with my accounts and documents. In these public copies, private details are replaced with placeholders. Nobody has set up the public copies from scratch yet, so please open an issue if a step is unclear.

## More Skills

[Marketing skills](https://github.com/anjaleeperera/marketing-skills) · [Career skills](https://github.com/anjaleeperera/career-skills) · [Productivity skills](https://github.com/anjaleeperera/productivity-skills)

## Contributing

Pull requests and issues are welcome. Please leave out personal details, passwords and API keys.

## Credits

`teach` is by [Matt Pocock](https://github.com/mattpocock/skills) (MIT). It is copied unchanged because I use it, and it isn't my work. `marketing-ai-digest` is my own.

## License

[MIT](LICENSE). Adapted skills keep their original licence in their own folder.
