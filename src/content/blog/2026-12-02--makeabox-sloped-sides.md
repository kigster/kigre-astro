---
title: "What's the difference between a sloped box and AI slop? The sloped box has a well-defined angle."
date: 2026-12-02
permalink: "/2026/12/02/makeabox-sloped-sides.html"
category: "Open Source"
tags: ["makeabox.io", "laser-cutting", "laser-cutter", "release", "humor"]
description: "MakeABox 5.0 lets the front of a box lean back at any angle you like, and refuses the ones plywood can't do. Meet SLOP/e: like AI slop, only with geometry."
heroImage: "/assets/images/posts/makeabox/v5/slanted-hero-image.avif"
comments: true
author: kig
draft: false
---

The front of a box can now lean back. On [MakeABox](https://makeabox.io) you pick an angle and how tall the front is before it starts leaning, and the site hands you up to seven panels that snap together. I call it **SLOP/e**. The lids took me twelve years. This took two months. I'd call that growth, but I'm not allowed to grade my own homework.

Merriam-Webster made "slop" its [2025 word of the year](https://www.smithsonianmag.com/smart-news/merriam-websters-word-of-the-year-for-2025-is-slop-the-ai-generated-junk-that-fills-our-social-media-feeds-180987887/): "digital content of low quality that is produced usually in quantity by means of artificial intelligence." Before that, it meant soft mud. I have produced my share of both. My contribution to the discourse is a box that differs from slop by exactly one letter.

Jokes aside, sloped sides have been the most requested MakeABox feature on GitHub, and I know why: the slanted panel is where we gadget makers like to mount an LCD or a touch screen.

## The banner nobody asked for

<figure>
  <img src="/assets/images/posts/makeabox/v5/full-screen.avif" alt="The MakeABox home page on a desktop, with a wooden announcement banner under the header reading 'v5.0 Sloped sides. The front of a box can now lean back at any angle', with Try it and Comment buttons and a Do not show again checkbox." width="1264" loading="lazy" />
  <figcaption>The v5.0 announcement. Pretend birch plywood, with a burnt edge where the pretend laser cut the slope.</figcaption>
</figure>

Open the site and a plank of plywood slides out from under the header and rocks gently, like a seesaw. I spent an evening asking an AI to make it wobble 30% more. I know that is slop-adjacent behavior. The wobble is excellent, though.

**Try it** switches to a sloped box. **Comment** opens the discussion board, where you can request a feature I will ship in 2038. If the plank annoys you, tick "Do not show again." I respect your boundaries, and so does `localStorage`.

## How the slope works

<figure>
  <img src="/assets/images/posts/makeabox/v5/slanted-box.avif" alt="MakeABox on a phone, previewing a 5 by 3 by 4 inch closed box whose front rises 1.2 inches and then slopes back at 45 degrees, with Slope and Front height fields below." width="360" loading="lazy" />
  <figcaption>A 5 × 3 × 4 inch box: the front rises 1.2 inches, then leans back at 45° until it meets the top.</figcaption>
</figure>

Choose **Front slopes back** in the shape menu, then set the **Slope** and the **Front height** where the lean begins. A front height of zero turns the whole front into a ramp. Nudge the angle with the arrow keys and the preview leans back and forth, which is more entertaining than it has any right to be. I have lost entire minutes to it.

## It tells you when you're asking for nonsense

<figure>
  <img src="/assets/images/posts/makeabox/v5/invalid-slant.avif" alt="MakeABox showing a red error: 'At 89° from a front of 1.6 in, nothing is left of the sloped panel in this material. Make the front lower.' The Slope field reads 89 and the Generate button is dimmed." width="360" loading="lazy" />
  <figcaption>89° from a 1.6-inch front, in quarter-inch plywood. The geometry respectfully declines.</figcaption>
</figure>

Here I asked for 89° from a 1.6-inch front. Purely for the screenshot, of course. At that angle, the joint where the front meets the sloped panel needs about fourteen inches of slope. The slope is 2.4 inches long. There is no panel, only a very thin rumor of one.

So the site says so, in red, and dims Generate. No confident, beautifully formatted PDF of a panel that cannot exist. No "Great question!" You may see where this is going.

## Things that belong in a box with a slanted front

Besides a screen, that is:

- **Your kids.** Not *in* it, legal is very clear on this (legal is me). But at 30° it makes a fine lectern for a seven-year-old's slideshow on why bedtime is a social construct.
- **The cat.** Cats do not care about angles. Yours will sit in it at every slope MakeABox allows, and several it refuses.
- **A ski jump for the hamster.** Front height zero, 20°, and a waiver signed by the hamster's attorney.
- **Your revenue chart.** Seen from the left, a sloped box goes up and to the right. Bring it to the board meeting.
- **Gerald, my sourdough starter.** He deserves a podium — he has outlived most of my side projects.
- **Your AI agent's output.** Finally, the slop goes in the slope. Store it at 45° so it drains.

## So what is the difference, really?

Slop has no angle. It leans whichever way the prompt leans, and it never tells you that nothing is left of the panel. A sloped box has exactly one angle - the one you chose - and the site checks that plywood can do it before you burn a sheet of birch finding out.

As for the one letter between them: in MakeABox, the **e** stands for *error message*. I'm still waiting for the chatbot that ships with one, and for the day I read my own. I'm working on both.

> [!NOTE]
>
> In all seriousness, though, I know why you all asked for this. The slanted panel is where we inventors and electronic gadget makers mount the LCD or the touch screen, angled so you can read it without leaning over the desk. You'll still have to draw the inside rectangle yourself, so the laser cuts a hole your part fits into, but that panel is the whole draw. That, or you're building a very small keyboard. :)

The counter went from 1,300,309 at my [last post](/2026/10/06/makeabox-second-act.html) to 1,305,527: five thousand box templates in two months. [Go lean one back](https://makeabox.io). If your cat ends up in it, post a photo in the [Discussion](https://makeabox.io/#discussion). Consider it the roadmap for version 6.
