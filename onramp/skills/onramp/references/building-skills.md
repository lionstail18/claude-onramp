# Building Their Custom Skills

In Phase 4 you turn what you learned about this person — plus the *safe* best parts of public
skills you vetted — into skills that are genuinely theirs. The goal isn't to install someone
else's skill wholesale; it's to write a personalized playbook the way a custom `/ads` or
`/video-thumbnail` skill is tailored to its owner.

**You handle the plumbing, not them.** The person you're helping does not need to understand
folders, YAML, or file structure — that's your job. Build it for them and then just show them
the one thing they care about: the command they type. Don't narrate the directory layout at
them unless they're curious.

## What a good skill looks like

A skill is a folder under `~/.claude/skills/<skill-name>/` containing a `SKILL.md`, plus
optional `references/`, `scripts/`, and `assets/`.

```
their-skill-name/
├── SKILL.md          (required — the playbook)
├── references/       (optional — detail loaded only when needed)
├── scripts/          (optional — reusable code for repetitive steps)
└── assets/           (optional — templates, examples)
```

`SKILL.md` has YAML frontmatter and a Markdown body:

```markdown
---
name: skill-name
description: What it does AND when to trigger it. Be specific and a little pushy about
  triggering — list the phrases this person would actually say, so it fires when they need
  it even if they don't name it.
---

# Skill Name

Clear, imperative instructions for how Claude should do this task well for this person.
Bake in what you learned in the interview: their tools, their preferences, their context.
```

## How to build each one

1. **Name it for how they'll think of it, and check it's free.** Short, lowercase,
   hyphenated, memorable — they have to type `/the-name`. Match their vocabulary ("invoices,"
   not "ar-automation"). Before creating the folder, **check `~/.claude/skills/` for a name
   collision** — if a skill with that name already exists, pick a different one rather than
   clobbering it.
2. **Write the description to actually trigger.** Include both what it does and the real
   phrases this person would type. Undertriggering is the common failure — be specific and
   slightly pushy (see how this very skill's description is written).
3. **Write the body for *them*.** Fold in their context from the interview: which app their
   data lives in, how they like output formatted, their constraints. Generic skills are
   forgettable; the personalization is the value.
4. **Borrow safely, write cleanly.** Take the strongest *vetted* ideas from the public skills
   and express them in your own clean instructions. Don't paste in code you didn't fully
   understand or that failed `security-review.md`.
5. **Bundle a script only if it earns it.** If the task has a deterministic, repetitive
   step, a small script in `scripts/` saves every future run from redoing it. Keep it simple
   and readable. Otherwise, instructions are enough.
6. **Keep `SKILL.md` focused.** If it's getting long (past ~400–500 lines), push detail into
   a `references/` file and point to it. Beginners benefit from a clean main file.

## Confirm it's installed and real

Before you tell them it's ready, do a quick sanity pass so you're not handing a beginner
something broken:

1. **Valid frontmatter.** Confirm `SKILL.md` opens with a `---` block containing a `name`
   and a `description`, and that the `name` matches the folder. Broken YAML means the skill
   won't load.
2. **Files in place.** Confirm the folder and `SKILL.md` actually exist under
   `~/.claude/skills/`, along with any `references/`/`scripts/`/`assets/` you mentioned.
3. **Dry-run it in your head against one real request.** Take an actual thing this person
   said they'd use it for and walk the instructions through it. Does the skill have what it
   needs — the right app/account, any data location, any script? If a step assumes a tool or
   login they don't have, fix it now or tell them what they'll need to set up.

Then tell the user the exact command they'll type to use it (`/their-skill-name`). You'll
demonstrate this properly in Phase 5.

## When to hand off to skill-creator

If a skill is involved enough that it really deserves test cases and iteration (e.g. it
produces something where quality varies a lot run to run), tell them the `skill-creator`
skill exists and can refine it through a proper test-and-improve loop later. But **always
leave them a working version now** — the point of the On-Ramp is that they end the session with
real, usable tools, not homework.

## Looping

After each skill, briefly return to the interview (Phase 4e): "That one's ready — is there
anything else that takes up your time we should set up?" Focus the session on their top 1–3
priorities and park the rest as "ideas for later" in the cheat sheet rather than building a
pile of shallow skills in one sitting. Check in every couple of skills (or ~15–20 minutes)
about whether to keep going or wrap up. Stop when their priorities are covered or they're
satisfied.
