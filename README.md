# OnRamp — your first day in Claude Code 🛫

**New to Claude Code? Feeling a little lost or overwhelmed? Start here.**

OnRamp is a free skill that gives you a warm, guided first day with Claude Code.
You don't need to know how to code. You don't need to know any jargon. You just
talk to Claude, and it sets everything up *with* you, live, on your computer.

In one friendly session, OnRamp will:

- 🗣️ **Get to know you** — a relaxed back-and-forth about who you are and what you'd
  love help with (work, side projects, studies, home life).
- 🧠 **Make Claude remember you** — it writes a `CLAUDE.md` notes file so every future
  Claude session already knows you, and you never have to re-explain yourself.
- 🔎 **Find & safety-check helpful skills** — it searches for the best existing tools for
  what you want to do, and security-reviews them *before* anything touches your computer.
- 🛠️ **Build you your own custom skills** — tailored to the things that actually eat your
  time, not generic templates.
- 📋 **Teach you how to use it all** — in plain language, and leaves you a personal cheat
  sheet you can open anytime.

You stay in control the whole way, and you can stop whenever you want.

---

## How to install it

There are two ways. Pick whichever feels comfortable — they end up in the same place.

### Option 1 — The easy command way (recommended)

This also lets you get updates later with one command. In Claude Code, type these two
lines, one at a time:

```
/plugin marketplace add lionstail18/claude-onramp
```
```
/plugin install onramp@claude-onramp
```

That's it. Now start your first day by typing:

```
/onramp:onramp
```

> 💡 When a skill is installed as a plugin, you call it with `plugin:skill`, which is why
> it's `/onramp:onramp`. Start typing `/onramp` and Claude Code will show it to you — just
> pick it from the list.

### Option 2 — The manual drag-and-drop way (no commands)

If you'd rather not type commands:

1. Click the green **`< > Code`** button near the top of this page → **Download ZIP**.
2. Unzip the file you downloaded.
3. Inside it, find the folder at `onramp/skills/onramp`.
4. Copy that `onramp` folder into your Claude Code skills folder so it lives at:
   `~/.claude/skills/onramp`
   *(On a Mac, `~` is your home folder. The `.claude` folder may be hidden — press
   `Cmd + Shift + .` in Finder to show hidden folders.)*
5. Restart Claude Code.

Then start your first day by typing:

```
/onramp
```

> 💡 Installed this manual way, it's just `/onramp` (no `onramp:` in front).

---

## What you'll have when you're done

- A **`CLAUDE.md`** that captures who you are and how you like to work.
- **One or more custom skills** built for the things you actually do.
- A **plain-language cheat sheet** (`~/.claude/MY-CHEAT-SHEET.md`) so you never feel lost.

You can re-run OnRamp anytime to add more — just call it again.

---

## Is it safe?

Yes — and OnRamp is built to *keep you* safe:

- It **never writes secrets** (passwords, API keys, card or bank numbers) into your files.
- It **security-reviews any public skill before copying anything** from it, and tells you
  plainly what it checked.
- It **never overwrites your existing files** — it reads what's there first and shows you
  changes before saving.

OnRamp is open source under the [MIT License](LICENSE) — you're free to read every line,
use it, and share it.

---

*Made by Dave Mason. If OnRamp helped you, share it with someone else who's feeling
intimidated by Claude Code.*
