# Pilot concept: eigenvectors

First draft of 8 Dec 2026. Mert called it good as a draft. Build step 3 revises it. A reviewer checks its maths in step 5.

## Opening question

A matrix sends (1, 0) to (3, 0) and (0, 1) to (1, 2). Which of four shown vectors stays on its own line?

## Scenes

1. A grid and one draggable vector v. A slider applies a matrix A. Most positions of v leave their line.
2. He drags v until Av lies on v's own line. That line lights up. He has found an eigenvector.
3. A stretch factor appears beside that line. It is an eigenvalue. A second line holds a second factor.
4. Presets change A: a shear with one such line, a rotation with none, a symmetric matrix with two perpendicular lines, a flip with a negative factor.
5. Notation arrives last: Av = λv, placed on his picture.
6. Proposed after his comment on multi-dimensional examples: a 3D rotation that he orbits with a finger. Its axis stays in place. That axis is an eigenvector with factor 1.

## Purpose line (draft, to verify against its source)

"A Mathematical Framework for Transformer Circuits" reads eigenvalues of an OV circuit to detect copying, and PCA of activations rests on eigenvectors of a covariance matrix.

## Closing check

A new matrix and four vectors. He picks one before a reveal.

## Worked answer for the opening question

A has columns (3, 0) and (1, 2).

- A sends (1, 0) to (3, 0). It stays on its line with factor 3.
- A sends (1, −1) to (3 − 1, −2) = (2, −2). It stays on its line with factor 2.
- A sends (0, 1) to (1, 2). It leaves its line.
