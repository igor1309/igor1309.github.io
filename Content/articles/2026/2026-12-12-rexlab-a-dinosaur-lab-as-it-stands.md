---
date: 2026-12-12 09:00
description: RexLab today, in one place: a dinosaur lab for children aged about 4 to 7, with three age levels, one dig-site world, coloring drawn to a written standard, tap safety and layout checked in a real browser.
tags: RexLab, React, Kids, Design, Showcase
---

# RexLab: A Dinosaur Lab for Small Hands, as It Stands

RexLab is a dinosaur web app for children aged about four to seven. It started in the summer as a handful of games for an iPad held sideways. Now it runs on tablets, phones and desktop browsers, has a dozen games around a catalogue of 62 creatures, and still has no account, no server and no analytics. Progress stays in the browser.

I have written about parts of it as they were built. This is the whole thing as it is now.

<div>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/images/portfolio/rexlab/home-dark.webp">
<img src="/images/portfolio/rexlab/home-light.webp" width="100%" alt="RexLab's home screen as a dig site: today's game in the sky with a big play button, the other games in pockets of sand and earth below" title="Home: today's game in the sky, every other game in the ground" />
</picture>
</div>

## One app for a four-year-old and a seven-year-old

The games are small and calm: compare sizes, sort dinosaurs into baskets, put a skeleton together, match a jaw to its owner, care for a visiting dinosaur, find pairs, brush sand off fossils, walk a maze, assemble a picture puzzle, colour.

A four-year-old and a seven-year-old want different things from the same game, so RexLab has three age levels: Hatchling, Explorer and Paleontologist. A parent sets the level once; a child can switch it inside a game, and that choice holds until the parent changes the setting. The games read the level and play their own version of it: more cards, a longer maze, more bones. How that rule was pinned down before any code is in [640 Scenarios Before Code](/articles/2026/2026-08-08-rexlab-640-scenarios-before-code/); the specs have since grown past a thousand scenarios.

## One world

The games used to look like eight separate apps. Now they share one place, a dig site from sky to bedrock. The sky holds titles, scores and the buttons a parent needs; the things a child plays with sit in the ground. Every screen was drawn first, in light and dark, English and Russian, for each level, and approved by eye before it merged. That story is [The Dig Site](/articles/2026/2026-11-08-rexlab-the-dig-site/).

## Coloring to a written standard

Coloring has a picture per creature for each level. The Explorer pictures had drifted towards the simpler Hatchling cartoons, so a standard was written down first: about 35 to 50 regions, the animal in its own proportions, its telling features as regions of their own, a scene around it. Every Explorer scene was then redrawn to it, and a test holds the floor. More in [Coloring for an Explorer](/articles/2026/2026-11-28-rexlab-coloring-for-an-explorer/).

<div>
<img src="/images/rexlab/coloring-explorer-parasaurolophus.webp" width="100%" alt="A Parasaurolophus coloring page by a swamp river, its crest, body and plants traced as broad regions" title="Parasaurolophus, an Explorer coloring scene" />
</div>

## Tap safety

Small hands double-tap, rest a palm and drag when they mean to tap. RexLab filters a second tap once, at the root of the app, so no screen has to think about it and none can forget. A quick double tap never answers the next question before the child has seen it. The rule and its tests are in [Tap Safety for Small Hands](/articles/2026/2026-08-15-rexlab-tap-safety-for-small-hands/).

## Layout checked in a real browser

Early on, fit was tested by rendering screens at a list of iPad window sizes. That said whether a screen fitted on paper. Now the layout tests open the app in Chromium through Playwright, at the edges of every window shape the app promises and at real devices, from an iPhone SE upright to a large desktop window, with each device's safe-area insets. They measure where the browser actually put each part, for every age level, and fail when a part does not fit the window. None of them models the stylesheet; they only read what was laid out.

That is what made phones possible. A design drawn for an iPad landscape breaks first on a phone held upright, and these tests are where it breaks.

## What is still rough

Not every game uses all three levels yet: Care plays the same way at every level, and Coloring has Hatchling and Explorer pictures, with Paleontologist reusing Explorer. The artwork is AI-generated, and each picture is still looked at by a person before it ships, which is the slow part. And it is a web app, so a child needs a grown-up to open it the first time.

The code, the specs and the tests are in [RexLab's public repository](https://github.com/igor1309/rexlab).
