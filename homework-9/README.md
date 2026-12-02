# Homework 9 · Correlation and Linear Regression

Self-contained interactive homework written in English and styled to match the light-themed Statistics Homeworks repository.

## Run

Open `index.html` in a browser. No build step or external dependencies are required.

## Publish within the existing repository

1. Copy the `homework-9/` directory into the repository root.
2. Add this item near the other assignments in the root `index.html`:

```html
<a class="item" href="homework-9/"><span class="tag">Completed</span><strong>Homework 9 · Correlation and Linear Regression</strong><p>An interactive exploration of covariance, Pearson correlation, both least-squares regression lines, the signed geometric-mean identity, and why independence implies uncorrelation.</p></a>
```

3. Commit and push. The `../` back link will then return to the homepage.

## Mathematical note

If `b_y|x = S_xy/S_xx` and `b_x|y = S_xy/S_yy`, then their product equals `r^2`.
The ordinary geometric mean yields `|r|`, while `r = sign(S_xy)*sqrt(b_y|x*b_x|y)`.
Regression and Pearson correlation require positive sample variances for both variables.

## Guided beginner-friendly edition

The page now includes a zero-prerequisite introduction, a step-by-step explanation of the regression minimizations, guided exercises for all five presets, and interpretation notes for the visual experiment.
