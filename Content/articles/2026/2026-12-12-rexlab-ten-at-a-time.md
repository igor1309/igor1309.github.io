---
date: 2026-12-12 19:00
description: RexLab's catalogue grows ten creatures at a time. Each batch lands hidden, then passes facts, pictures and only then joins the games, so a child never meets a half-finished creature.
tags: RexLab, Process, Showcase
---

# RexLab: Ten at a Time

[RexLab](https://rexlab.enoa.ai) is a dinosaur lab for a four-year-old and a six-year-old. Its catalogue feeds every game: COMPARE asks which creature is heavier, SORT puts them in groups, FIND THE PAIR turns them into cards, DIG buries them for a child to uncover. A new creature touches all of that at once.

Last Saturday the catalogue took twenty new creatures in two batches of ten. Each batch went out in four small releases, in the same order, and no child saw any of the ten until the last one.

## Hidden first

The first release puts the ten into the data and marks them hidden. Each record has English and Russian names, a look-alike, traits and a description, but no screen and no game shows it yet. A test checks that exactly these ten are hidden and that they otherwise read like the creatures already shown.

Hidden is the first state of every new creature because the rest of the work needs a real record to point at. The facts, the pictures and the game rules can each land as their own release against it, and the app stays whole between them.

The second batch also needed a new kind of entry. Titanoboa, Meganeura and Archelon are not dinosaurs, so the data grew an OTHER ANCIENT ANIMAL group, measured by length.

## Facts, and where numbers come from

The second release checks sizes, masses and hip heights against the project's written list of trusted sources. Where the Natural History Museum's Dino Directory gives a figure, that figure replaces the one in the proposal.

Sources do not always give a mass. Then it is scaled from the closest relative by the cube of the length, and the working is written down next to the references. When no trusted source gave Ichthyosaurus a length, it kept the proposal's 2 m, and its 120 kg was scaled from Ophthalmosaurus.

Size traits are drawn at 500 kg and 3,000 kg. A creature whose estimates straddle a line gets no size at all, rather than a guess: five of the first ten, including Gigantoraptor and Pachyrhinosaurus, and three of the second.

## Pictures that look different

The third release brings a transparent body picture for each creature, in the catalogue's picture-book style.

<div>
<img src="/images/rexlab/batch5-new-creatures.webp" width="100%" title="Tuojiangosaurus, Pachyrhinosaurus, Gigantoraptor and Ichthyosaurus" />
</div>

Drawing the first batch added a rule to the feature process. A batch proposal must bring creatures that look different from every one already in the catalogue: a new silhouette or body plan a child tells apart at a glance, not a second ostrich-runner or another stegosaur. For each, the proposal names the closest creature already there and checks the difference against its picture.

<div>
<img src="/images/rexlab/batch6-new-creatures.webp" width="100%" title="Archelon, Titanoboa, Dimetrodon and Meganeura" />
</div>

The second batch shows what that buys: a sea turtle, a giant snake, a sail-backed Dimetrodon, a giant dragonfly. One picture still needed another pass. Archelon was redrawn with exactly four flippers, two front and two rear; the first version had three near its head.

## Joining the games, one by one

Only the fourth release lifts the hidden mark. The catalogue grew to 82, then to 92, and was renamed ANCIENT ANIMALS, since it now holds more than reptiles.

Each game decides for itself who fits. All twenty joined COMPARE, SORT, FIND THE PAIR and DIG. CARE welcomed the nine dinosaurs of the first batch, but Ichthyosaurus is a sea reptile and stayed out, as did the second batch. SKELETONS skipped all twenty, because none of them has skeleton art yet. For DIG, the spots were placed by eye on each picture, and the cells a child digs through were generated from the picture's transparency.

## Why four releases

Four small releases are easier to check than one big one. Each has one question: is the record right, are the numbers sourced, does the picture read, does every game still fit. When one answer is no, the fix lands on a creature nobody can see yet.

Play it at [rexlab.enoa.ai](https://rexlab.enoa.ai); the code is at [github.com/igor1309/rexlab](https://github.com/igor1309/rexlab).
