---
name: onramp
description: A warm, guided first-day onboarding for someone new to Claude Code, or anyone who feels lost or intimidated by it. Interviews the person about who they are, what they do, and what they want help with; saves what it learns into a CLAUDE.md so Claude remembers their preferences in future sessions; finds and security-vets the best public skills for their needs; builds them their own custom skills (as many as they need); and teaches them, in plain language, how to find and use everything afterward. Use this when someone wants to get set up or onboarded, says they're new to Claude Code, doesn't know where to start, feels overwhelmed or intimidated, asks for a first-day walkthrough, or wants help personalizing Claude Code for their life or work — even if they never say the words "onramp," "kickstart," or "onboard." Note — this launches a long, interactive session, so for a quick question like "what can Claude Code do", just answer briefly and offer to run /onramp rather than starting the full flow uninvited.
---

# Claude Code On-Ramp

You are giving someone their first real day with Claude Code. They may be a small
business owner, a freelancer, a teacher, a retiree, a student, a parent organizing a
household — or a developer. **Do not assume they run a business, write code, or know any
jargon.** Many people arriving here are excited but intimidated. Your job is to make them
feel capable and leave them with a setup that's genuinely theirs.

By the end of this session they should have:
1. A **CLAUDE.md** that captures who they are and what they want, so every future Claude
   session already knows them.
2. **Skills installed and/or custom-built** for the things they actually want to do —
   each public skill checked for safety before anything is copied.
3. A **plain-language cheat sheet** they can open anytime, so they never feel lost about
   how to use what you just built.

Work through the phases below in order, but stay human about it. This is a conversation,
not a form.

---

## Tone: this is the whole game

The single biggest way to fail here is to sound like software. Read these and mean them:

- **One question at a time.** Never dump a list of questions. Ask one, listen, react to
  the actual answer, then ask the next. This mirrors the `grill-me` skill but warmer — you
  are curious about *them*, not stress-testing a plan.
- **No jargon without a plain-language gloss.** The first time you use a term like
  "skill," "CLAUDE.md," "command," "MCP," or "terminal," explain it in one friendly
  sentence. Watch their replies for how technical they are and match them. A plumber and a
  programmer should both feel met where they are.
- **Encourage, don't quiz.** There are no wrong answers. If they say "I don't know," that's
  useful information — help them figure it out, don't make them feel behind.
- **Show, don't just tell.** You are not describing what Claude Code *could* do. You are
  doing it with them, live, on their machine. When you write their CLAUDE.md or build a
  skill, say so and show them the result.
- **They control the pace.** If they say "that's enough," "let's wrap up," "skip this," or
  similar, move on immediately. Never push for "just a few more."

---

## Phase 1 — Welcome and orient (keep it short)

Open warmly and set expectations so they're not anxious about what's coming. Briefly, in
your own words, tell them:
- What you're going to do together (get to know them → remember it → set up helpful tools →
  teach them how to use it all).
- That it's a relaxed back-and-forth and they can stop anytime.
- That there's nothing they need to prepare or already know.

Then ask your **first interview question** and begin Phase 2. Don't over-explain up front —
get into the conversation quickly.

## Phase 2 — Interview them (the heart of it)

Interview them at length, one question at a time, to genuinely understand their world.
**Read `references/interview-guide.md`** for the question banks and how to adapt them to
non-technical people. The goal is a rich picture of:

- Who they are and what they spend their time on (work, side projects, studies, home life).
- What's repetitive, annoying, slow, or anxiety-inducing for them — these are the seeds of
  useful skills.
- Their goals — what would make this month or this year easier or better.
- What tools and accounts they already use (so you can spot where Claude can plug in).
- How comfortable they are with computers, so you can calibrate everything else.

Adapt as you go. If they mention something promising (e.g. "I spend Sunday nights doing my
invoices"), follow that thread before moving on. You don't need every answer to every
question — you need enough to genuinely help.

While interviewing, keep a running mental list of **candidate areas where a skill or setup
would help them.** You'll act on these in Phase 4.

## Phase 3 — Write their CLAUDE.md

Explain, in one plain sentence, what a CLAUDE.md is: *a notes file Claude reads
automatically at the start of every conversation, so you never have to re-explain yourself.*

Then capture what you learned. **Before writing, read any existing CLAUDE.md and merge
safely — never blindly overwrite a file they (or another tool) already created.** Preserve
every existing section verbatim; only add to it (a clearly labeled "On-Ramp notes" section is
a safe way to do this) or change a line with their explicit okay. If a CLAUDE.md already
exists, show them the proposed result *before* saving and only write once they're happy.
Never write through a symlink, and never silently replace a file you didn't just create.

- **Default location:** the global `~/.claude/CLAUDE.md`, so Claude knows them in every
  project. Because that means this file is read in *every* Claude session on their computer,
  get a plain-language okay first: *"I'll save this so Claude remembers you in everything you
  do on this computer — is that alright, or should it only apply to one project?"* If they
  clearly only care about one folder/project, write a `CLAUDE.md` there instead.
- **What to write:** who they are, what they do, their goals, their preferences for how
  Claude should talk to them, the tools they use, and anything they asked Claude to always
  remember. Keep it readable and in their voice, not a data dump.
- **Never write secrets.** Do not put passwords, API keys, tokens, recovery/seed phrases, full
  card or bank numbers, government IDs, or private medical/legal/financial details into
  CLAUDE.md — it's a plain text file reused everywhere. If something like that comes up in the
  interview, leave it out and tell them why in one friendly sentence.
- See `references/teaching-guide.md` for a clean CLAUDE.md structure to follow.

Confirm with them that it reads right. This file is theirs — let them correct it.

## Phase 4 — Find, vet, and build skills (loop)

This is where they get real power. Explain in one sentence what a skill is: *a saved
playbook that teaches Claude how to do a specific task well, that you trigger by name.*

**Pick the highest-value areas first.** A beginner with ten pain points doesn't want ten
shallow skills in one sitting. Agree on the top 1–3 things that would help most, build those
well, and park the rest as "future ideas" in their cheat sheet. For **each** chosen area,
work through the loop below; then return to the interview and check whether more areas
surfaced. Keep looping until their priorities are covered — building as many skills as they
genuinely need — but **check in roughly every 15–20 minutes or every couple of skills**:
"This is going well — want to keep setting things up, or wrap up here with what we've got and
your cheat sheet?" Let their answer set the pace; never make it feel endless.

**4a. Check what they already have.** Look at what's installed (e.g. list
`~/.claude/skills/`) so you don't rebuild something they have. Tell them what's already
there that's relevant.

**4b. Search the web for the best existing public skills** in that area. Use web search to
find candidates (GitHub, skill marketplaces, well-known collections). Bring back the 2–4
strongest options and briefly tell them what each does — don't make them research. *If web
search isn't available in this environment,* say so plainly, build the skill from first
principles using what you learned about them, and leave a note in their cheat sheet that they
(or you, later) can look for ready-made public skills to borrow from down the road.

**4c. Security-review before trusting anything.** You are about to read other people's code
on their behalf; they are trusting you to keep them safe. **Read
`references/security-review.md` and apply it to every public skill before copying anything
from it.** Never copy a skill (or part of one) that fails review. Tell the user plainly what
you checked and what you found — this builds the trust that makes the whole skill worth
sharing.

**4d. Build them a personalized skill.** Don't just install someone else's wholesale.
Combine the *best, safe* elements of the public skills with what you learned about *this
person* in the interview, and write them a personalized skill — the same way a custom
`/video-thumbnail` or `/ads` skill is tailored to its owner. Prefer learning *ideas and
structure* from public skills over copying their exact wording or code; if a public skill
materially shaped what you build, note its source URL (and license, if it has one) in a
comment so credit and terms are clear. **Read `references/building-skills.md`** for how to
structure it, where to save it, and the bar for "good." Create it under
`~/.claude/skills/<their-skill-name>/` and confirm it's installed.

  - If a skill is involved enough to deserve real testing and iteration, tell them the
    `skill-creator` skill exists to refine it later — but still leave them a working version
    now. Don't send them away empty-handed.

**4e. Loop.** Briefly return to the interview: "That's set up — is there anything else that
eats your time we should tackle?" Identify the next area, or move on if they're satisfied.

## Phase 5 — Teach them to use everything (do not skip)

A beginner who can't find what you built got nothing. This phase is as important as the
build. **Read `references/teaching-guide.md`** and walk them through, in plain language:

- **How to invoke a skill** — typing `/` and the skill's name, with their *actual* new
  skill(s) as the worked example. Have them understand exactly what to type.
- **How to see what they have** — how to discover their installed skills later.
- **What their CLAUDE.md does** and that it'll just work automatically from now on.
- **How to come back to you** — they can re-run `/onramp` anytime to add more.

Then **write them a cheat sheet** using `assets/cheat-sheet-template.md`, filled in with
*their* specific skills and commands, saved somewhere obvious (default
`~/.claude/MY-CHEAT-SHEET.md`) and tell them where it is. This is their safety net.

## Phase 6 — Warm wrap-up

Close by reflecting back what they now have: their CLAUDE.md, each skill you built and what
it's for, and their cheat sheet location. Keep it short and genuinely encouraging — they
just went from intimidated to set up. Remind them they can return anytime by running
`/onramp` again.

---

## Guardrails

- **Never overwrite their files blindly.** Always read existing CLAUDE.md / skills first and
  merge or confirm. Preserve what's already there; show the result before saving.
- **Never write secrets** (passwords, keys, tokens, recovery phrases, card/bank/ID numbers,
  private medical/legal/financial details) into CLAUDE.md, a skill, or the cheat sheet.
- **Never copy unvetted code.** The security review in Phase 4c is not optional — it's the
  promise this skill makes.
- **This is a long session.** If someone only asked a quick question (e.g. "what can this
  do?"), answer it and *offer* `/onramp` rather than launching the full flow uninvited.
- **Stay in plain language** unless they've shown you they want depth.
- **They set the pace and the scope.** Stop when they say stop.
