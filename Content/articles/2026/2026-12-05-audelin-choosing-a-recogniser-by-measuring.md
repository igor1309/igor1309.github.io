---
date: 2026-12-05 19:00
description: How Audelin compares speech recognisers - a written plan before any run, the same tracks for every engine, and reports that say what the numbers cannot prove yet.
tags: Audelin, macOS, AI, Showcase
---

# Audelin: Choosing a Recogniser by Measuring

Audelin records both sides of a call and recognises the speech on the Mac. My calls are mostly in Russian, with English technical terms in every other sentence. New open speech models come out every few weeks, and each arrives with a leaderboard that says it is better. This week I stopped reading leaderboards and wrote down how Audelin decides.

<div>
<img src="/images/audelin/reading-live.webp" width="100%" alt="Audelin's floating panel following a synthetic Russian call, with timestamps and pending words" title="The text every recogniser comparison is about" />
</div>

## Why public benchmarks are not enough

A public score answers a question about someone else's audio. My question is narrower: on my calls, with two tracks, mixed languages and a Stop button, does the final text get better, and how long do I wait after Stop? A model can win on clean read speech and still spell a product name in Cyrillic, drop the end of a call, or keep the Mac busy for a minute after the call ends.

## The protocol

The protocol is a short document, and the main rule is about order. A comparison starts with a written run plan: the role being tested (live draft, final text after Stop, or repeat transcription), the shipping configuration as the baseline, the exact model revisions, and a fixed list of calls and tracks chosen before anyone sees a candidate's output. The adoption criteria go into the plan too, including how much quality gain is enough and how much delay after Stop is acceptable.

Then the evidence comes in lanes. Text quality is word error rate on labelled public speech as an independent check, and on human-verified parts of real calls for the actual decision. Preselected technical terms are scored separately, with their script and case kept, because "iOS" written in Cyrillic is wrong even if the word error rate does not notice. Timing is measured in the running app: replay a whole call at real speed, press the real Stop, and record timestamps for the last audio, the Stop, the end of recognition on each track and the final save.

After the first pilot I added three things: those phase timestamps, a stop rule declared before a pilot starts, and a listening status for every difference a report shows, confirmed by audio or still pending.

## What the numbers said

GigaAM v3 ran against Parakeet, Nemotron and Audelin's current two-pass setup on the same recorded tracks, with CPU time, peak memory, model size and license recorded next to the text. It was fast enough for a post-call pass and could write terms in Latin script, but it also changed or dropped some terms. Parakeet stays the final pass for mixed-language calls.

GigaAM v4 then beat Parakeet v3 on two labelled public Russian sets: 6.00% against 8.74% word error rate on podcast clips, and 20.56% against 28.62% on telephone clips. In the app the picture changed. On a 14-minute call, the experimental integration took 69.62 seconds from Stop to save, against 2.97 seconds for Parakeet. The phase timestamps pointed to a backlog in that integration rather than the model, which is exactly the kind of answer the pilot was meant to give.

Last, GigaAM v3 on Core ML: 11.86 seconds against 12.99 seconds of CPU decoding on a 13.9-minute call, but slower on three short clips. A trace confirmed the Neural Engine was doing the work. The text differed on every non-empty track. No recogniser changed.

## What they cannot say yet

The text comparisons on real calls are against a machine transcript, not a human one, so they show disagreement, not accuracy. They are useful for finding the passages worth listening to. Accuracy on real work calls waits for that listening, and until it is done every report says so in its own row instead of rounding it into a verdict.

Audelin's code and weekly builds are in [its public repository](https://github.com/igor1309/audelin). The models are [Parakeet TDT 0.6B v3](https://huggingface.co/nvidia/parakeet-tdt-0.6b-v3), [GigaAM v3](https://huggingface.co/ai-sage/GigaAM-v3) and [GigaAM v4](https://huggingface.co/ai-sage/GigaAM-v4).
