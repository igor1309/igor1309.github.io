---
date: 2026-12-13 19:00
description: RexLab's ninth game is about listening. On an iPad it played nothing, while Web Audio reported that everything worked. Five releases in one day made it heard, and the lessons became written requirements.
tags: RexLab, Web, Audio, Process, Showcase
---

# RexLab: Silent on an iPad

[RexLab](https://rexlab.enoa.ai) got a ninth game last weekend: WHO SOUNDS HOW? A creature's sound plays, and the child picks which of two to four creatures made it. The game itself took one change. Making an iPad actually play its sounds took five more, all on the same day.

## The game

There are five rounds at each of the three age levels, Hatchling, Explorer and Paleontologist, with stars, a best score per level and an offer to try the next level after a strong round. A sound board lets a child play all nine creatures' sounds freely. Like the rest of the site it comes in English and Russian, light and dark, and respects reduced motion. With the sound off, it draws each sound as a wave, so the game can still be played in silence.

<div>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/images/rexlab/who-sounds-welcome-dark.webp">
<img src="/images/rexlab/who-sounds-welcome-light.webp" width="100%" alt="WHO SOUNDS HOW? welcome screen: a Parasaurolophus with a sound button, the three age levels, PLAY and SOUND BOARD" />
</picture>
</div>

The screens were designed first and approved from the design frames before any code was written. Browser tests check the question, result and sound board at phone, iPad, wide and sideways sizes.

## No sound, and no error

The first report from the iPad was short: there is no sound. Nothing in the code said so. The audio context read `running`, every promise resolved, and no silent badge appeared.

The cause was the audio session. Safari on iOS and iPadOS starts a page on the ambient session, and the Ring/Silent switch mutes that session. Web Audio and speech through it produce nothing, without an error. The site had only ever sounded on devices with the switch off, and in Chromium.

The fix asks for a `playback` session through `navigator.audioSession`, but only when a game first makes a sound or speaks. A page that never sounds keeps the browser's choice, so browsing the site leaves another app's music alone.

<div>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/images/rexlab/who-sounds-question-dark.webp">
<img src="/images/rexlab/who-sounds-question-light.webp" width="100%" alt="A WHO SOUNDS HOW? question: the sound drawn as a wave, a LISTEN button and three creatures to choose from" />
</picture>
</div>

## Five releases in a day

Each fix let the next problem be heard.

- **Length.** Now the sounds played, but as fractions of a second. Each pulse faded from its peak across its whole length, and on a tablet's own speaker the tail was inaudible. A pulse now holds its peak and falls only over its last third, so a 1.1-second call is heard for 1.1 seconds. A test fails on the old envelope.
- **Loudness and a stuck context.** The sounds were quiet, and after the first round they stopped. The loudest peaks went from about a quarter of full scale to three quarters. The silence was iOS moving the audio context to `interrupted`, after which it refuses to resume. A context that will not run again is now replaced by a fresh one in the same tap.
- **No speech.** It still went quiet after several sounds. The page's own speech, read out on the result screen, was the likely interrupter, so the game stopped speaking: names and hints are shown as words. Replaced contexts are now closed, so they no longer pile up against the browser's per-page limit.
- **One loudness.** Measured offline, the energy a tablet speaker can play spanned about 17 dB across the nine sounds. Each sound family got a measured level, low sounds got harmonics in the playable band, and now every sound lands within 1.2 dB of its loudness step. A browser test renders all nine and checks that.

## From fixes to requirements

The last change was docs only. The lessons were written down as a spec for hearing the sounds: they play in Silent mode, at full length and even loudness, with no silence after the first round and no speech. The sound code's length and peak promises were recorded next to the thresholds the level test checks. The feature process gained a manual check of sound changes on an iPad, because the browser tests could not reproduce what happened on the device.

Play it at [rexlab.enoa.ai](https://rexlab.enoa.ai); the code is at [github.com/igor1309/rexlab](https://github.com/igor1309/rexlab).
