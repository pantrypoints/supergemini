---
heading: Unit 2
title: "Social Cycles for Moneyless Insurance"
date: 2026-11-27
# Socio-Political changes are caused by changing wave-cycles of society
weight: 3
image: "/graphics/social/cycles.png"
description: ""
writer:
  name: Juan
  url: https://www.linkedin.com/in/jundalisay/
icon: "Juan"
---


We use social cycles to profile each society to know the probable outcomes of elections, political changes, protests, conflicts, IPOs, etc. This is based on the patterns of mentality of the society-organism.

As a system, one of the most important applications of this predictive ability is for insurance. 

Currently, most catastrophe models assume hazard is stationary. They estimate how often disasters co-occur across countries from roughly 20 years of instrumental data, then run models such as Monte Carlo. 

For rare joint events—such as diasters that happen at odds of 3 out of 100,000, that sample is far too small. The tail is noisy, and exact enumeration fails beyond a handful of countries.

Social cycles adds data to predict disasters with the premise that mentality creates reality. Since disasters are negative reality, then they are caused by negative mentality. 

<!-- Our proposal attacks this from three directions: an exact benchmark engine, a regime layer built on Socrates' social cycles, and a quantum-inspired layer for the joint tail. The same machinery is designed to scale from a single household to a global pooling fund, and to treat wars and financial crises with the same logic as earthquakes and floods. -->

### The core idea: hazard moves with mentality

A society cycles through four mentalities in a fixed order: **worker, warrior, thinker, trader**, then back to worker. Each phase has a positive and a negative variation. A phase lasts 12 to 20 years (a country-specific parameter *L*), and several cycles compose civilisational eras of roughly 240 to 400 years.

The working hypothesis is that disasters cluster in negative phases:

- **Natural disasters and revolutions** in negative worker and negative trader phases
- **Wars** in negative warrior phases
- **Economic crises** in negative trader phases

The philosophical premise, following Hume and Jung, is that collective mentality shapes material events—that a natural disaster is, in our terms, a materialised psychic explosion. But the evaluation is empirical and does not depend on that premise: the cycle layer is kept only where it improves out-of-sample prediction. If it fails a null test or a held-out test, the pipeline falls back to the data-calibrated model and reports that result.

<!-- ## Three layers, one engine

**1. Benchmark layer.** An exact re-implementation of the ADB Kyrgyz Republic–Tajikistan model: compound Poisson earthquake rates, a 25-state Markov chain, precipitation triggers, a 100-state annual space, and a three-year convolution. With all regime multipliers set to 1, it reproduces all five targets in all five scenarios of Table 5. This is the credibility anchor. -->

### Regime layer

For country *i* in year *t*, the phase is set by a clock, and hazard rates become:

> λᵢ,ₖ(t) = λᵢ,ₖ × θᵢ[φᵢ(t), s] × gᵢ(t) × nᵢ(t)

where θ is a rate ratio per phase and polarity, *g* is a long-run climate trend, and *n* is a bounded news factor. The shared-event rate, precipitation rates, and the 25-state generator are rebuilt each year, so the three years of a bond term are no longer identical. Phase length and anchor year are uncertain, so we sample them per Monte Carlo path—giving the jump behaviour a static model lacks.

<!-- **3. Quantum and quantum-inspired layer.** The annual joint distribution over *n* countries has 10ⁿ states—100 for two countries, 100,000 for five. We represent it as a matrix product state with small bond dimension (shared events create low-rank dependence), use amplitude estimation for the rare tail (oracle calls scaling as 1/ε instead of 1/ε²), and a daily Ry-gate flip circuit for scenario generation. Any advantage is conditional on fault-tolerant hardware, and we report the break-even rather than assume it. -->

## Why this scales from personal to global

The joint-loss equation is level-independent. A unit *u* can be a country-peril pair, a firm, a household, or a policy, and *p(x)* is the dependence structure over them. The same engine therefore:

- **Scales up** to a global fund—for example, countries pooling against trade disruption
- **Scales down** to personal insurance
- **Horizontally integrates man-made perils**: war enters as a negative-warrior peril, financial crisis as a negative-trader peril, driven by the same regime clock

This is the basis for what we call **moneyless insurance**: a system that resolves risk at the hierarchy of person → town → province → country → planet ("cycles within cycles"), spreading risk and responsibility through fellow-feeling rather than selfish interest. The ADB challenge is the two-country, *L* = 1 instance of that hierarchy.

<!-- ## What Phase 1 must prove

The proposal is deliberately falsifiable:

- **Mode A** (benchmark) must reproduce Table 5.
- **Mode B** (data-calibrated) uses USGS and Open-Meteo base rates with no cycle; deviation from Table 5 here comes from data alone.
- **Mode C** (full) adds cycle, trend, and news. The difference between C and B is the regime effect.

We hold out the 2023–2025 Kyrgyz floods from every fit and score all three modes on held-out years with proper scoring rules. We compare fitted cycles against phase-randomised surrogates and against cycles fitted on one era and tested on the next. The cycle multiplier is applied only where the null p-value is below 0.05 and the out-of-sample gain is positive.

We report a first run plainly: a placeholder catalogue of seven events put cycle-adjusted targets between +87% and +506% above Table 5, but the null p-values were 0.29 and 0.44—no statistical support, and zero out-of-sample gain because the training window held no events. That run shows what Phase 1 must resolve: the sourced multi-century catalogue, not the placeholder, is the real test.

## The honest limits

Free phase length, anchor year, and polarity can fit almost any short list of events—the null test, held-out years, and pre-registration are the controls. News phase labels are lexicon-based and subjective; we publish the lexicon and measure agreement with human labels. Three flood years cannot establish a cycle. Quantum advantage is conditional on hardware. And regime-based exclusion or loading in personal insurance could be discriminatory or non-compliant—any such use needs actuarial, legal, and ethical review before deployment. -->
