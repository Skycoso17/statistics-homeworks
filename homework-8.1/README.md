# Homework 7 · Four Ways to Converge

Interactive statistics homework comparing convergence in probability, almost surely, in mean square (L²), and in distribution, with emphasis on the Weak/Strong LLN, CLT, variance additivity, the √n scaling, dependence, and confidence intervals.

## Run locally

Open `index.html` in any modern browser. No installation, build step, external packages, or server is required.

## Repository integration

Copy the `homework-7` folder into the root of `Skycoso17/statistics-homeworks`, then insert this entry under **Assignments** in the root `index.html`:

```html
<a class="item" href="homework-7/"><span class="tag">Completed</span><strong>Homework 7 · Four Ways to Converge</strong><p>An interactive comparison of modes of convergence, the Law of Large Numbers, Central Limit Theorem, √n scaling, and the influence of independence on statistical inference.</p></a>
```

## Experiments

A. LLN sample paths from Bernoulli trials.
B. Rare, growing spikes showing convergence in probability without L² convergence.
C. Square-root scaling of independent sums and averages.
D. Standardized Bernoulli averages approaching the standard normal distribution.
E. Effect of equicorrelation on the sample-mean standard error.
F. Confidence-interval half-width and the 1/√n rate.

All experiments are calculated in browser JavaScript using `Math.random()`; reported mathematical formulas are theoretical, not estimates. The simulations provide intuition and are not proofs.
