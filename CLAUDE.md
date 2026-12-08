# EasyMath

A study app for Mert Yazan. It teaches linear algebra through visuals he can drag and scrub, in the spirit of 3Blue1Brown. He opens a concept five to ten times until it sits.

This file is the brief for every Claude Code session on this repository. It was written on 8 Dec 2026 from a planning document. `docs/decisions.md` holds his decisions with dates. `docs/pilot-eigenvectors.md` holds the first concept's script.

## State

- No code exists yet. This repository holds a brief only.
- First build: one pilot page on eigenvectors, for an iPhone screen.
- Each build step ends at a gate. Ask Mert before starting the next step.

## Boundaries

- This app is Mert's own side project. It sits outside his career plan.
- Never write to his career-plan documents or his Notion pages from this project. Never add this app to them.
- No time caps and no stop rules apply. He rejected both on 8 Dec 2026.

## What the app is

- **Interactive visuals. No videos.** Each animation runs on a slider that he drags at his own speed.
- **A home-screen web app on his iPhone.** It gets an icon, runs full screen and works offline after a first load. A native shell (Capacitor plus Xcode) stays a later option. Its visual code would be reused unchanged.
- **Two hosts for the pilot.** GitHub Pages from this repository, and a published Claude page. He compares both.
- **Plain web technology.** HTML, CSS and JavaScript with canvas or WebGL. Keep dependencies few. Propose any framework to him before adding it.

## Design principles

From 3Blue1Brown's linear algebra series. A style study (build step 1) checks and extends them.

1. One visual object stays on screen through a whole concept.
2. A transformation moves continuously, so each grid line can be followed.
3. Colours stay fixed across scenes: one per basis vector, one for a vector under study.
4. Geometry comes first. Notation appears after its picture.
5. Each concept opens with one question.

Three changes fit his use:

- Scrubbing replaces playback.
- Answering comes before viewing. Each page asks one question before its reveal.
- Each page states one line on a concept's use in interpretability.

All code and drawings are original. Copy no frames, assets or characters from 3Blue1Brown's videos.

## Multi-dimensional examples

Mert finds higher-dimensional examples hard to visualise. He asked for emphasis on them.

- Each concept after the pilot carries at least one 3D scene that he can orbit by touch.
- Beyond three dimensions, use projections, slices and matrix heatmaps.

## Concept page format

Every concept page has four parts, in this order.

| Part | Content | Length |
| --- | --- | --- |
| Question | One question he answers before any reveal | One tap |
| Visual | A scene he can drag and scrub | Three to six scenes |
| Purpose | One line on its use in interpretability | One sentence |
| Check | One variant question after his last scene | One tap |

## Structure

| Part | Holds |
| --- | --- |
| Scene engine | Grid, vectors, tweened transformations, formula labels, a scrub slider, touch dragging, 3D orbiting |
| Concept data | Per concept: scenes, question, answer options, purpose line, check. One file per concept. |
| Visit log | Date, concept, answer given, right or wrong. Storage is undecided. |

iPhone constraints: portrait layout, one scene per screen, thumb-sized touch targets, a dark background, offline use after a first load.

## Concepts

Pilot: eigenvectors.

Later, each after his go: projection, change of basis, rank and low-rank maps, orthogonality, singular value decomposition.

## Build steps for the pilot

| Step | Output | Gate |
| --- | --- | --- |
| 1. Style study | `docs/style.md`: palette, easing, pacing, scene grammar, with sources | Mert reads it |
| 2. Existing tools test | One line per tool on eigenvectors (Immersive Linear Algebra, 3Blue1Brown's interactive lessons, Mathigon): keep or drop, with a reason | Mert reads it |
| 3. Content script | Final scenes, question, options, and a purpose line with a checked source | Mert approves it |
| 4. Engine and pilot page | A page that runs on an iPhone screen | Check it by screenshot |
| 5. Review | A fresh reviewer checks each scene's maths and each answer | Fix what it finds |
| 6. Trial | Mert uses it from his home screen and compares it with 3Blue1Brown's own lesson | His call on what comes next |

Steps 1 and 2 can run in parallel.

## Correctness

A wrong visual teaches a wrong intuition. Write out a worked answer for every question. Have a fresh reviewer check each page's maths before Mert sees it.

## Writing for Mert

These rules apply to docs, reports and replies. Use judgement for on-screen copy.

- One idea per sentence.
- Simple past for past events.
- Name the referent. Avoid "this pattern" or "that approach".
- No closing general truths.
- No "X, not Y" sentence endings.
- State costs and doubts plainly.
