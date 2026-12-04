# Six-treatment IV system with two latent confounders and outcome proxies

## Research question

- **Primary domain.** `iv`
- **Keywords.** Multiple treatments; Multiple instruments; Latent confounding; Outcome-inducing proxies; Linear structural effects.
- **Question and intended use.** Estimate the causal coefficient of treatment X5 while six treatments share two hidden Gaussian confounders and six observed instruments.
- **Behavior under test.** Joint IV and auxiliary-variable approaches use the complete instrument matrix; one-instrument-per-treatment matching and ordinary regression can be biased under shared latent confounding.

## Study design and data source

- **Motivation and references.** Wang Miao, Wenjie Hu, Elizabeth L. Ogburn and Xiaohua Zhou (2022), [*Identifying Effects of Multiple Treatments in the Presence of Unmeasured Confounding*](https://doi.org/10.1080/01621459.2021.2023551), *JASA*. [Author manuscript](https://arxiv.org/abs/2011.04504), v5 §6.1 equations (18)–(19), physical PDF pp.22–23. We read the displayed matrix layout from the PDF page itself. Published-version matching remains for scientific review.

**Status and provenance.** Candidate for scientific review. The source evaluates the six-dimensional coefficient vector. To comply with the scalar collector, this packet registers coordinate β5=1 while retaining all six treatments, six IVs and two outcome-inducing proxies. The invalid-IV variant on p.23 is not bundled as a separate family.

**Family scope.** One multivariate linear IV population, not six mechanisms for six β coordinates. Changing n (source 1000 or 2000) or seed does not create a new family.

- **Population and sampling.** Independent individuals; source draws independent standard-normal roots for U, Z and all errors. Observed table has 15 columns.

## DAG and identification

- **Variables and causal structure.** Z1–Z6 affect the six treatments through η. U1,U2 affect treatments and Y, inducing endogeneity. Treatments cause Y. W1,W2 are observed noisy proxies of U. There is no direct Z→Y path in this source case.
- **DAG edges.** `Z -> X, U -> X, X -> Y, U -> Y, U -> W`
- **Assumptions.** Structural consistency and no interference. Z independent of U and all errors, exclusion, rank-relevant first stage. The full 6×6 η has nonzero determinant; source IV1 uses all six IVs. W proxies help the auxiliary/proximal comparisons but are not privileged labels of U.

## Variables and data-generating process

- **Variables and observed input.** Z1–Z6, X1–X6, W1–W2 and Y. U and all Gaussian roots are hidden; β5 is not a generated column.
- **Draw order and scenarios.** Draw U∼N(0,I2), Z∼N(0,I6), εX∼N(0,I6), εY∼N(0,1), εW∼N(0,I2) independently; form X, W, then Y. One fixed source setting.

### Structural equations

- **Structural parents.** `Z -> X, U -> X, X -> Y, U -> Y, U -> W`

```math
\begin{aligned}
X&=\alpha U+\eta Z+\epsilon_X,\\
Y&=\beta^\top X+(1,1)U+\epsilon_Y,\\
W&=2U+\epsilon_W,\qquad \beta=(1,1,1,1,1,1)^\top.
\end{aligned}
```

```math
\alpha=\begin{pmatrix}0&0\\1&0\\1.5&1\\2&-2\\2.5&1\\2&-1\end{pmatrix},\qquad
\eta=\begin{pmatrix}
1&0&0&0&0&0\\0&1&0&0&0&1\\0&0&1&0&0&0\\
0&0&0&1&0&0\\0&0&0&0&1&0\\1&0&0&0&0&1
\end{pmatrix}.
```

```math
U\sim N(0,I_2),\quad Z,\epsilon_X\sim N(0,I_6),\quad
\epsilon_Y\sim N(0,1),\quad\epsilon_W\sim N(0,I_2),
\quad\text{all independent}.
```

| Symbol | Meaning | Definition or setting |
| --- | --- | --- |
| $`U,Z`$ | Hidden confounders, observed IVs | U is two-dimensional; Z six-dimensional. |
| $`X,W,Y`$ | Treatments, observed proxies, outcome | Six X columns, two W columns, scalar Y. |
| $`\alpha,\eta,\beta`$ | Fixed source coefficients | Matrices and vector above; no per-table resampling. |
| $`\theta`$ | Registered scalar target | $`\beta_5=E\{Y(x+e_5)-Y(x)\}=1`$, holding other treatment coordinates fixed. |

## Data-generating process and estimand

- **Estimand.** Fifth structural treatment coefficient β5=1, equal to the average outcome contrast under a one-unit intervention on X5 while X1–X4,X6 and U are held fixed. The source evaluates all six β coordinates; selecting β5 is an explicit scalarization, not a different DGP.
- **Truth check.** Independent symbolic intervention subtraction leaves β5. Verify η determinant is nonzero and that U5-loading is nonzero (the fifth treatment is genuinely confounded). A fixed-root check compares the generator equation to direct matrix multiplication.

## Benchmark comparison

- **Output and comparator.** A point/interval estimate for β5 using six-IV 2SLS, the source auxiliary-variable estimator and ordinary least squares as a confounded comparator. All methods use only observed columns; W may be used by proxy methods, not by an oracle.
- **Scoring and replication.** Source reports 1000 replications at n=1000 and 2000. Future benchmark can report bias, RMSE, interval coverage/length and failure counts for the same β5 target. No estimator comparison has been run in this packet.

## Materials and access

- **Public materials.** Journal DOI and author arXiv manuscript; no PDF or author code redistributed.
- **Reproduction and protected materials.** Independently written private ZIP includes source matrices, generator, truth, verifier and local smoke report. Scientific review should confirm that selecting β5 is acceptable for the project and that η's displayed row/column order matches the published simulation.
