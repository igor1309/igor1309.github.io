---
date: 2026-12-05 12:00
description: Audelin records both sides of a call and streams a live transcript, and a small agent thread can follow that stream to answer questions and correct claims while the call is still running.
tags: Audelin, macOS, AI, Showcase
---

# Audelin: A Live Transcript an Agent Can Follow

Audelin is a native macOS app for calls. It records the microphone and the call audio as two separate tracks, recognises both on the Mac, and shows the words in a floating panel while people are still speaking.

The panel is the part I use most. It does not take focus from the call window, so I can keep working in the call and still read. A word appears as a draft and becomes final when the recogniser settles it; the transcript is a stream, not a file that appears at the end. While the conversation continues I can select a phrase and hold it, scroll back to something said a minute ago, and return to the live end without the view jumping. That sounds like a small detail until a call runs for an hour.

<div>
<img src="/images/audelin/reading-live.webp" width="100%" alt="Audelin's floating panel following a synthetic Russian call, with microphone and speaker symbols, timestamps and pending words" title="The live panel while the call continues" />
</div>

After the call, Audelin can name the far side: Zoom's speaking indicator, a browser extension for Telemost, and a heavier diarization pass over the recording. The calls window keeps recordings, transcripts, tags and notes together. Notes are optional and off by default; they run through a local Claude CLI with an editable template, and the settings say where the transcript would go and what it costs.

## Following the stream

The live transcript is written to disk as the call runs. A small local program reads that file and serves the words as server-sent events on loopback, so another process can follow the same call without touching the audio.

That is the base for a skill I use called follow the call. An agent thread subscribes to the stream and gets the call in overlapping windows. It does not transcribe anything and it does not write notes; notes are Audelin's job. It watches for two things only: a question the project already answers, and a claim that contradicts a decision the project has made. For the first it gives a short answer with the source; for the second a short correction with the source. Routine talk gets no message.

The point is not a second assistant talking over the call. The point is that the context I would otherwise copy into the chat by hand is already there: the agent has read the project, hears the call, and speaks only when the project has something to add. Before following starts it says where both sides' speech goes, because that stream leaves the Mac for the thread's model. If the text stops coming, it says so once.

## What is still rough

This is an experiment, not a product with a support page. It needs macOS 26 and Apple silicon, and live recognition is the part I keep measuring: latency, CPU and the cost of a long call are all still moving. The rest of the app is ordinary Swift: a menu bar item, a calls window, a browser extension, and a set of tests that run on the Mac.

The code and the weekly signed builds are in [Audelin's public repository](https://github.com/igor1309/audelin).
