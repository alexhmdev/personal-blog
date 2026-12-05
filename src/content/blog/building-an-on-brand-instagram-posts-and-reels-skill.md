---
title: "Building an On-Brand Instagram Posts and Reels Skill for Coding Agents"
description: "How I built a coding-agent skill that turns a short brief into PNG slides, an animated reel, and a caption — in a project's own design system, with a validator so the model cannot invent prices or claims."
pubDate: 2026-12-05
tags: ["AI Agents", "Architecture", "NodeJs", "Instagram"]
---

# Building an On-Brand Instagram Posts and Reels Skill

I'm building a startup, Kodu Labs, and one of its products is a launcher — a builder, so to speak — for creating AI agents aimed at small and medium businesses (PyMEs). In Mexico that is a very underserved niche: SMBs often don't have access to high-caliber tools, or they don't know how to use them, and that's where we and our services come in.

To automate new posts about Kodu Agents and Kodu Labs, I built a coding-agent skill with Claude. We currently use it to generate posts through Grok Bot and Claude: not just slides, but animated reels, using the fonts, styles, and design system of whichever project you pick — in my case, Kodu Agents.

Here is the hook from a [reel we published](https://www.instagram.com/kodulabs_mx/reel/DgYtaIkAU4z/) for Kodu Agents: “Mientras atiendes, tu agente agenda tus citas.” It uses the same Kodu Agents design system the skill follows; the motion in this one was built with an earlier HTML-to-ffmpeg method, not the skill’s reel renderer.

![Hook frame from a published Kodu Agents reel: white text on an indigo field reading “Mientras atiendes, tu agente agenda tus citas.”](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/kodu-consultorio-hook.webp)

I'm finishing it so other people can install it on their own projects. Here is a technical walkthrough of how it works.

---

## The Architecture

The central decision is simple: **the agent writes and chooses; fixed templates paint.** If a model is allowed to invent CSS or layout for every post, the brand drifts. So the agent only edits a `spec.json`. A validator checks the facts. A headless browser renders the pixels. The skill never publishes anything — you post by hand.

```
brief
  │
  ▼
[setup, if needed]  detect the project → confirm the brand → post.config.json
  │
  ▼
agent writes spec.json
  │
  ▼
validate  (claims, prices, language, lengths)
  │
  ▼
Chromium (network blocked)  ──►  slide-N.png
  │
  ▼
agent reviews each PNG  (at most two correction rounds)
  │
  ├──►  caption.md
  │
  └──►  [if you asked for a reel]
        motion, seekable by time  ──►  video.mp4  (1080×1920, H.264, no audio)
  │
  ▼
you review and publish
```

Brand, theme, fonts, prices, and rules live in one project file, `social/post.config.json`. The first time you use the skill, a setup assistant looks for your name, domain, language, logos, colors, and font files — it reads the project as data and never runs your code — then shows you a summary. Nothing is written until you confirm that summary. Answering the setup questions is not the confirmation.

---

## 1. The Spec Is the Only Thing the Agent Writes

A post is one to eight slides, in 1:1, 4:5 (the default for an Instagram feed), or 9:16 for stories. There are five templates: `field` (a large line on a color field), `chat` (an example conversation), `channels`, `stat` (a single figure), and `price` (a plan whose numbers are read from your prices file — the agent never types them).

The images below were rendered from the skill's Harbor Bakery demo — a fictional brand, not a real bakery. A `field` slide, then a `chat` slide:

![A Harbor Bakery field slide on a teal background, with the headline “Fresh bread, every week.” and the subhead “Baked this morning, at your door.”](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/harbor-bakery-field.webp)

![A Harbor Bakery chat slide titled “Change your box in a minute,” showing an example conversation where a customer swaps rye for sourdough.](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/harbor-bakery-chat.webp)

Here is an illustrative spec for the same kind of post, also for a fictional bakery, not a real campaign:

```json
{
  "slug": "weekend-box",
  "format": "feed_4_5",
  "platform": "instagram",
  "slides": [
    {
      "template": "field",
      "tone": "primary",
      "headline": "The weekend box is back.",
      "sub": "Four pastries, one loaf, ready Saturday morning."
    },
    {
      "template": "chat",
      "tone": "light",
      "turns": [
        { "from": "customer", "text": "Do you still have the weekend box for Saturday?" },
        { "from": "agent", "text": "Yes — pickup from 8:00 to 11:00. Shall I reserve one?" }
      ]
    },
    {
      "template": "price",
      "tone": "light",
      "plan": "weekend-box"
    }
  ],
  "caption": "Saturday morning, already packed. Reserve your weekend box before we sell out.",
  "hashtags": ["#HarborBakery"],
  "cta": { "label": "Reserve this Saturday" },
  "userFacts": []
}
```

`userFacts` is the escape hatch for a figure that is not in the prices file: it must appear in the brief verbatim, or the validator rejects it.

One lesson from posting on Instagram: images are not clickable, so a drawn button is misleading. The call to action on the last slide is text with an arrow by default. A pill button is only for placements where it can actually be clicked, and the validator warns if you use it on Instagram.

---

## 2. A Validator in Front of the Renderer

A model that is good at copy is also good at inventing a discount, a testimonial, or a statistic that sounds right. Before any pixel is drawn, the validator checks the spec against the project's own rules: claims you have banned, made-up social proof, every price against the prices file (including the tax label and any required disclaimer), language rules — for Mexican Spanish, that includes catching Argentine *voseo* — and lengths, tones, and templates.

A price slide never lets the agent type the figures. This one is from the Café Aurora demo, in Mexican Spanish, with the tax label and the shipping disclaimer that the config requires:

![A Café Aurora price slide for Plan Clásico at $649 + IVA al mes, listing four 250 g bags, plan perks, and a note that shipping is billed separately.](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/cafe-aurora-price.webp)

A `stat` figure has to come from the prices file or from `userFacts`. Here the “8” is a quantity from Café Aurora’s plans:

![A Café Aurora stat slide on an orange field, with a large 8 and the label “bolsas al mes en el plan Maestro.”](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/cafe-aurora-stat.webp)

The validator is a safety net, not a substitute for reading the post before you publish it. If a check fails, the agent is supposed to fix the text, not silence the error by deleting a tax label. Messages follow the project's language, Spanish (`es-MX`) or English.

---

## 3. Rendering Is a Headless Browser, Offline

Slides are fixed HTML templates, not a canvas library and not an image model. **Playwright** launches Chromium at 1080 pixels wide, injects the spec, waits for fonts and images, and takes a PNG screenshot. Network requests are blocked, so typography has to come from a local font file — a family that exists only on a CDN cannot be used. If a text box overflows, the renderer exits with a distinct status; the agent shortens the copy and tries again, then looks at every PNG for clipped text, weak hierarchy, orphan lines, spelling, the logo, and contrast. At most two correction rounds.

I chose a real browser over drawing the layout in code because I wanted the same typography and spacing as the project's design system, pixel for pixel, and I did not want the model improvising a new layout when a headline ran long.

---

## 4. Reels from the Same Spec

If you ask for a reel, the same `spec.json` is enough. There are no extra motion fields and no CSS written per post. The renderer always lays the video out at 1080×1920; it does not change the format of the slides. An early agent run rewrote the spec to `story` and left the PNGs inconsistent. The instruction now is: keep the slide format, the reel is already 9:16.

Here is the Harbor Bakery field slide in that vertical story layout — same copy as the 4:5 feed image above, with the content in Instagram’s safe area:

![A vertical 9:16 Harbor Bakery reel frame of the same “Fresh bread, every week.” field slide, with more empty space above and below the type.](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/harbor-bakery-reel-field.webp)

Animation is a function of time, not a running clock. For each frame, the code seeks to an instant `t` and paints that state: a horizontal push between slides, a soft entrance for headlines and prices, chat bubbles one by one, and a typing indicator before the agent or the team replies. Because the state comes only from `t`, a given frame comes out the same on any machine, and the last frame of a slide matches the static PNG.

```javascript
// Illustrative: every frame is computed from a timestamp.
function seek(time) {
  applyTransition(time);
  applyEntrances(time);
  applyTypingIndicator(time);
  return signatureOfCurrentState();
}
```

If the state has not changed, the previous capture is reused. Duration follows how much unread text is on the slide — a perk list you already showed counts less. You can set a reading pace, or pass a maximum length and let the renderer pick the pace. If it cannot fit the cap, it says so instead of speeding past what a person can read.

Here is a frame mid-typing, then a short clip of that chat sequence, and the full 30-second reel (no audio):

![A vertical Harbor Bakery reel frame: the customer has asked to swap rye for sourdough, and the bakery assistant’s bubble shows a typing indicator.](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/harbor-bakery-reel-typing.webp)

![A short clip of the Harbor Bakery reel: the assistant’s typing indicator appears, then the reply bubble.](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/harbor-bakery-reel-chat.gif)

<video src="/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/harbor-bakery-reel.mp4" controls playsinline muted preload="metadata" width="360"></video>

The file is H.264 at 30 fps, with no audio track (add music when you publish). Color is tagged as BT.709 so brand colors do not shift in the player. That needs a full **ffmpeg** with `libx264`; the binary that ships with Playwright is not enough.

---

## 5. From a Kodu-Only Skill to Something You Can Install

The first version was wired to Kodu Agents: tokens taken from the landing, prices taken from the product's plans, voice and forbidden claims taken from the product docs. That is the version we use today to generate posts for Kodu Labs.

The same reel is live on [@kodulabs_mx](https://www.instagram.com/kodulabs_mx/reel/DgYtaIkAU4z/). It is part of a Consultorios series: the agent books appointments while you are with a patient. The frames use the Kodu Agents brand tokens and fonts the first version of the skill already followed. The motion itself was built with that earlier HTML-to-ffmpeg pipeline, not the seekable renderer in section 4. The schedule is example data, not a real client.

![A frame from the published Kodu Agents reel: a sample consultorio schedule under the headline “La cita queda en tu agenda,” with a 5:00 p.m. first appointment marked “Agendada por tu agente.” The card is labeled “Ejemplo ilustrativo.”](/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/kodu-consultorio-agenda.webp)

<video src="/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/kodu-consultorio-reel.mp4" poster="/images/blog/building-an-on-brand-instagram-posts-and-reels-skill/kodu-consultorio-poster.jpg" controls playsinline preload="metadata" width="360"></video>

The version I am finishing is the same engine, made generic. Your colors, logo, fonts, prices, and rules come from `post.config.json`. A `doctor` script checks Node 20+, one npm package (`playwright-core`), Chromium, and, for reels, ffmpeg. It asks before installing anything, downloads a Chromium build into the user cache, and never deletes an existing browser. It never installs ffmpeg for you: if that is all that is missing, you still get PNG slides.

It is meant to load as a skill folder in **Claude Code** (a plugin, or a copy under `.claude/skills/`) and **Cursor** (under `.agents/skills/`), and to run on **Grok Bot** from an attached zip, on its own machine. I have been tightening the instructions after real agent runs — including waiting for an explicit confirmation before saving the brand config.

Linux continuous integration on Ubuntu now installs the dependencies from scratch, on Node 20 and 22, and renders both of the fictional demo brands as slides and as a reel. A clean install is also tested on a local Apple Silicon Mac. Windows has not been tested yet.

---

## Known Limits

- The skill does not publish or connect to any social network.
- Fonts must be files in the project; a logo with live text should have that text converted to paths, or it will depend on whatever fonts the machine has.
- Currency is formatted one way: symbol before the number, comma for thousands, dot for decimals.
- Technical error messages from the scripts are still in Spanish; validator messages follow the project's language.
- I am still finishing the public release. The working name is `social-post`. When it is ready to install, I will share the path.

---

## Key Takeaways

1. **Let the model write a structured spec; keep layout in fixed templates.** If the agent can invent CSS, the brand will drift. If it can only fill a schema, the templates stay in charge of the design system.
2. **Validate facts before any pixel is drawn.** Prices, banned claims, and invented social proof do not belong in a review of typography. A figure should come from the project's prices or from words the user actually wrote.
3. **Drive every video frame from a timestamp.** A seekable animation is reproducible, the last frame can match the still, and you can fail honestly when a reel will not fit the length you asked for.

The point of the skill, for me, is to get this work in front of more people — first the posts about Kodu Agents, and then the skill itself, so others can install it and use it on their own projects. I'm finishing that release now.
