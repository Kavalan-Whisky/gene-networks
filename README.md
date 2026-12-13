# 基因調控網絡模擬器｜開關與振盪器

Live: https://kavalan-whisky.github.io/gene-networks/

Interactive gene regulatory network editor/simulator (zh-Hant UI, single-file, no dependencies).

## Features
- Presets: mutual-repression toggle switch (bistable), 3-gene repressilator oscillator, self-activation positive feedback, activation cascade
- Hill-function ODEs integrated with RK4; time-series chart; phase plane with nullclines for 2-gene networks
- Parameter sliders: production α, degradation δ, Hill coefficient n, threshold K
- Knock-out / overexpress selected gene; pulse perturbation to flip the toggle
- Network editor: add/remove genes (up to 6), add/remove activation/repression edges
- Steady-state detection from max |dx/dt|; pause/play, reset, speed control; touch + mouse

## How it works
`dx_i/dt = α·Π f(regulators) − δ·x_i`, with repression `f=1/(1+(x/K)^n)` and activation `f=(x/K)^n/(1+(x/K)^n)`. Nullclines are solved analytically for the 2-gene case; intersections are fixed points.

## Caveats
Educational simplification: one concentration variable per gene (no separate mRNA/protein), deterministic (no molecular noise), shared parameters across genes, dimensionless illustrative values. Not for medical/research use.
