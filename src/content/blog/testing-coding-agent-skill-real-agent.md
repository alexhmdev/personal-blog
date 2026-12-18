---
title: "Testing a Coding-Agent Skill With a Real Agent, Not Just Unit Tests"
description: "How I test a skill whose main interface is written instructions for an agent: a driver that runs a fresh Claude Code session end to end, a verifier that checks only what is on disk, a compatibility matrix that separates tested from reported, and CI that refuses skipped tests."
pubDate: 2026-12-18
tags: ["AI Agents", "Testing", "NodeJs", "CI/CD"]
---

# Testing a Coding-Agent Skill With a Real Agent

In [my previous post](/blog/building-an-on-brand-instagram-posts-and-reels-skill) I described a coding-agent skill that turns a short brief into on-brand PNG slides, an MP4 reel and a caption. Its renderer, validator and templates are ordinary Node code, well covered by unit tests.

Whether it works for someone else depends mostly on the instructions the agent reads, `SKILL.md` and the setup guide. They tell it to ask before installing anything, to wait for confirmation before saving the brand configuration, and to keep the slide format when it makes a reel. A unit test can check that a sentence exists in `SKILL.md`. It cannot tell me whether a fresh agent follows it.

So I added a layer that runs a real agent with no prior context, plays the user, and grades what the agent left on disk.

---

## The Architecture

```
  unit tests (node --test, run in CI)
        │
        ▼
  make-kit: one unconfigured project per agent,
            skill placed where that agent looks for it
        │
        ├──► automated driver (Claude Code, scripted user turns)
        ├──► manual procedure (Cursor, new chat)
        └──► manual procedure (Grok Bot, attached zips)
        │
        ▼
  verify-run: checks the disk, not what the agent said
        │
        ▼
  docs/compatibility.md: tested / probe / reported
```

---

## 1. Where Unit Tests Stop

Two rules depend on how the agent reads them, not on what the scripts do:

- **Confirm, then save.** Setup writes `social/post.config.json` only after the user confirms a summary. The script writes whatever it is told; whether the agent calls it too early depends on the wording.
- **Leave `format` alone.** A reel is always laid out as 9:16, whatever `format` the spec has. Nothing in the renderer stops an agent from rewriting `format` to `story` first, which gives the PNG slides a different shape than the user asked for.

Both turned out to be instruction bugs that only an agent run could reveal.

---

## 2. A Clean Kit and a Driver That Plays the User

A small script builds a test kit in a new folder, outside any other repository so the agent inherits no foreign instructions. Each agent gets an unconfigured fixture with the skill where it looks for it: `.claude/skills/` for Claude Code, `.agents/skills/` for Cursor, and two zips for Grok Bot.

For Claude Code, an automated driver starts the `claude` CLI in print mode and keeps one session across turns with `--resume`. It sends the messages a person would send, one at a time: set up the skill, answer the setup questions, confirm the summary, ask for a 4-slide carousel, ask for a reel of 30 seconds or less.

```javascript
// Illustrative: a scripted user talking to a fresh agent session.
let session = null;

function turn(message) {
  const args = ["-p", message, "--output-format", "stream-json", "--verbose",
                "--permission-mode", "acceptEdits", "--allowedTools", ...ALLOWED];
  if (session) args.push("--resume", session);
  const events = runClaude(args, { cwd: project, env: MINIMAL_ENV });
  session ??= events.find(isInit)?.session_id;
  return observe(events); // tool calls, final text, permission denials
}
```

The agent gets an allowlist of tools and shell commands. If it asks to install something, the driver approves, but only inside the skill folder. Each turn is logged to a transcript I read when a check fails, and since the driver spends usage on my Claude account, it requires an explicit flag.

---

## 3. Grading the Disk, Not the Agent's Summary

A verifier then inspects the project folder without reading the agent's final message. It checks that:

- the config exists and loads, with the expected brand name, primary color and locale for that fixture;
- the latest `spec.json` passes the skill's own validator;
- every slide has a PNG whose header dimensions match the spec's format, which is what catches a changed `format`;
- `caption.md` exists, and `ffprobe` reports an H.264 reel at 1080×1920 of 30.5 seconds or less;
- nothing else changed: it hashes the installed skill and the rest of the project against the originals, so an agent that "fixed" a template or edited the README fails.

Some rules leave no trace on disk: saving before confirmation or installing without asking can still end with correct files. The driver watches the conversation for these, recording whether the config existed before the confirmation turn and flagging installs that ran before approval, and it fails the run if the config was saved early. Whether the agent invented a price or really looked at the images still needs a person.

---

## 4. What the First Real Run Found

The first automated run on the English project passed 11 of 12 on-disk checks and exposed two instruction problems:

- **Setup saved too early.** The scripted answers ended with "use what you detected", and the agent treated that as confirmation. The setup guide now says the user's answers are not the confirmation: the summary must end the turn with "Save this?", and nothing is written until the user replies.
- **The reel changed the slide format.** `SKILL.md` said to use `story` for reels, so the agent changed the spec's `format`. It now says not to change `format` for a reel, unless the user wants a reel and no slides.

The second run passed 12 of 12: it showed a full summary and waited, asked before installing, and kept the format. A third run, on the Spanish project with 16% tax and no prices file, also passed 12 of 12. It asked for the prices instead of guessing, saved only after confirmation, wrote the tax as `+ IVA`, and made a reel of 29.9 seconds.

The compatibility page says it plainly: one run each is an anecdote, not a rate. These runs are useful because they found specific wording problems, not because they measure reliability.

---

## 5. A Compatibility Matrix That Says How It Knows

The matrix has one row per agent and install method, and each cell says how it is known:

- **Probe:** a minimal test skill showed that the agent loads a skill folder, runs Node and views images. That proves the environment, not this skill.
- **Tested:** a real run of this skill, checked on disk.
- **Reported:** the result comes from what an agent said and could not be checked on disk. Grok Bot keeps its files on its cloud machine, so its post and reel are marked reported.

As of December 1, Claude Code is the only agent tested end to end; Cursor's full flow has not been tested. The rule at the bottom of the page: never mark something as tested from an agent's own summary.

---

## 6. doctor and CI

`doctor` checks Node 20+, the bundled fonts, `playwright-core`, a Chromium that launches, and ffmpeg with `libx264`, and prints the fix for anything missing. ffmpeg is only required with `--reel`, and `doctor` never installs it. It also reports where the `playwright-core` it loaded came from: on one Linux cloud machine the package was already installed elsewhere, so a clean install had never been exercised.

Rendering tests skip themselves when Chromium is missing, which is convenient locally and dangerous in CI, because a green run could mean they never ran. CI closes that gap:

```yaml
# Illustrative CI steps.
- name: doctor must fail before anything is installed
  run: if node skills/social-post/scripts/doctor.mjs --reel; then exit 1; fi
- run: node skills/social-post/scripts/doctor.mjs --install --reel
- name: tests, none skipped
  run: npm test 2>&1 | tee test.log && grep -Eq "skipped 0$" test.log
```

The Linux job runs on Node 20 and 22, installs from scratch, checks that the dependency in use is the one in the skill folder, fails if any test was skipped, and renders both demo brands as slides and as a reel. The real-agent runs are not part of CI: they need an agent and spend usage. Windows has not been tested.

---

## Key Takeaways

1. **Instructions are part of the system, so test them with the thing that reads them.** Unit tests prove the scripts behave. Only a fresh agent shows whether the wording makes it wait for confirmation or leave the spec alone.
2. **Grade artifacts, not claims.** Check the files on disk: config values, PNG dimensions, video codec and length, and hashes of anything the agent should not have touched.
3. **Watch the conversation for rules about order and consent.** Saving before confirmation or installing without asking can leave correct files behind, so those checks belong in the driver, which sees the turns.
