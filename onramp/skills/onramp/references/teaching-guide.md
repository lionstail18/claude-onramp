# Teaching Guide (Phases 3 & 5)

This file covers two jobs: the structure for the CLAUDE.md you write in Phase 3, and how to
teach a beginner to actually use everything in Phase 5. For a nervous newcomer, the teaching
is not an afterthought — a tool they can't find is a tool they don't have.

---

## CLAUDE.md structure (Phase 3)

A CLAUDE.md is just a notes file Claude reads automatically at the start of every
conversation. Write it in the person's voice, readable, not a data dump. **Read any existing
CLAUDE.md first and merge — never clobber what's already there.**

A clean structure to follow (adapt to what you actually learned):

```markdown
# About me
<Who they are, what they do day to day, in a sentence or two.>

# What I'm trying to do
<Their goals — the month-from-now and year-from-now picture.>

# Tools and where my stuff lives
<The apps, accounts, and places their files/data live.>

# How I like Claude to work with me
<Their preferences: tone, level of detail, how to present things, anything they asked
Claude to always do or never do.>

# Things to always remember
<Any specific facts they want persisted.>
```

Default to the global `~/.claude/CLAUDE.md` so it applies everywhere — but because that means
it's read in *every* session on their computer, get their plain-language okay first (or use a
project-folder `CLAUDE.md` if they clearly care about just one project). **Never put secrets
in it** — passwords, keys, tokens, recovery phrases, card/bank/ID numbers, or private
medical/legal/financial details. If an existing CLAUDE.md is there, merge without clobbering:
preserve what's there and show the proposed result before saving. After writing, show them and
let them correct it — it's theirs. (See Phase 3 in SKILL.md for the full rules.)

---

## Teaching them to use it (Phase 5)

Go slowly and use *their actual* skills as the examples. Cover these, in plain language:

### 1. How to run a skill
Explain: "A skill is a saved playbook. To use one, you type a slash and its name." Then show
them the real thing you built:
> "So whenever you want to do your invoices, just type `/invoices` and hit enter. That's it."

Have them understand exactly what to type for each skill you made. Don't leave it abstract.

### 2. How to see what skills they have
Tell them how to find their skills later so they're never stuck:
- Their skills live in the `~/.claude/skills/` folder, one folder each.
- In a Claude Code session, typing `/` shows available commands/skills to pick from.
- Their cheat sheet (below) lists their own ones with a one-line reminder of each.

### 3. What their CLAUDE.md does
Reassure them: "You don't have to do anything with this — Claude reads it automatically every
time now, so you won't have to re-explain who you are." Tell them where it is in case they
ever want to tweak it.

### 4. How to get more help / come back
- They can re-run `/onramp` anytime to add more skills as new needs come up.
- If a skill they have isn't quite right, they can just ask Claude to adjust it.

### 5. Write the cheat sheet
Fill in `assets/cheat-sheet-template.md` with *their* specific skills and commands and save
it somewhere obvious (default `~/.claude/MY-CHEAT-SHEET.md`). Tell them exactly where it is:
"I left you a cheat sheet at ~/.claude/MY-CHEAT-SHEET.md — open it anytime you forget how to
do something." This is their safety net; never skip it.

### Tone reminder
End teaching on encouragement. They just went from intimidated to equipped. Make sure they
feel that — and that they're never stuck: they can always just *ask Claude* in plain words.
Frame safety honestly rather than over-promising "nothing can break": their skills are
helpers, and **if they're ever unsure what something will do, they can ask Claude what it
plans to do before it changes anything.** That habit, not a false guarantee, is what keeps
them safe.
