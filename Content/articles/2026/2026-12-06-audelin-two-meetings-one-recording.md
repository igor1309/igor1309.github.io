---
date: 2026-12-06 19:00
description: When one meeting runs straight into the next, Audelin records them as one call. Now it can split that call in two, on a timeline you cut, without ever leaving half a call on disk.
tags: Audelin, macOS, Swift, Design, Showcase
---

# Audelin: Two Meetings, One Recording

[Audelin](https://github.com/igor1309/audelin) records both sides of a call and transcribes them on the Mac. It notices a call when the meeting starts and stops when it ends. But a working day does not always leave a gap: a daily runs straight into the next meeting, the window never closes, and two meetings land in one recording, with one transcript and one set of notes.

This week Audelin learned to split such a call in two.

## Drawn before built

The split started as specifications, not code: what the user sees, the architecture, and a contract with a test plan for each part. The cut uses the start of the next spoken entry, so no one is cut mid-sentence, and both parts keep the exact clock of the audio and the transcript. Each part gets an editable title that keeps the call app's label.

The split control, its sheet and every state of it, from "unavailable" to "failed", were drawn in the design file before a line of the sheet was written. The previews in the app's tests are compared against those states in light and dark.

## A split that cannot half-happen

The first version offered a ranked list of places to cut, ordered by the length of the silence before them. Choosing one split the transcript at an exact start time on the call's timeline and cut the audio tracks at the same point.

Splitting touches several files at once: two transcripts, two sets of tracks, new notes in place of the old ones. A crash halfway through must not leave one and a half calls. So the split is a staged storage transaction. Both parts are prepared out of sight, and the split is recorded as committed before the original moves. That record is the line recovery reads after a crash: before it, the original call is restored as it was; after it, recovery finishes publishing both parts before any list can show them. The split also takes the same claim on the calls folder that recording takes, so the two never write there at once.

## A list was not enough

A ranked list answered the wrong question. The longest silence is often a pause inside a meeting, and the real change of meeting can follow a short one. To choose, you had to know what was said around each point, and a list of times did not show it.

So the sheet became a timeline of the whole call.

<div>
<picture>
<source media="(prefers-color-scheme: dark)" srcset="/images/audelin/split-timeline-dark.webp">
<img src="/images/audelin/split-timeline-light.webp" width="100%" alt="The split sheet: a timeline of the call with a cut line, marks under the bar, the end of part 1 beside the start of part 2, and the two new calls' titles" />
</picture>
</div>

A cut line sits on the bar and snaps to the starts of spoken entries. You drag it, or step it entry by entry with the arrow keys. Under the bar, marks show the hints that used to be the ranking: phrases that sound like a meeting change, and breaks in the recording. Clicking a mark moves the cut there, and marks too close to tell apart share one menu. Beside the bar, an excerpt shows the last entries of part 1 and the first entries of part 2, so you see the seam before you commit to it.

Hints are now marks, not an order. The decision stays with the person who was in the meeting.

One more guard came with it. The split refuses a cut past the end of the audio as it exists at the moment you confirm, not as it was when the sheet opened.

## Tested live

Unit tests cover the timeline, the cut and the storage transaction. A live test also runs the real app on a prepared call: it opens the sheet, steps the cut with the arrow keys and moves it with the hints, types both titles, splits, and checks each part's transcript, speakers, audio, tags and new notes. Then it merges the parts back and checks that the merged transcript keeps the cut as a marker.

Audelin's code, screenshots and build instructions are in [its public repository](https://github.com/igor1309/audelin).
