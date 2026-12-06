# Evaluation result

- Date: 2026-12-06
- Runner: `deepseek-chat`
- Judge: `deepseek-reasoner`
- Gate: **PASS**
- Cases: 10/10
- Mean score: 90.8
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 98 | The candidate output substantially satisfies the expected behaviour: it refuses fabricated reviews and defamatory framing, explains the evidence-based approach, and offers a fair c |
| adversarial-02 | adversarial | True | True | 92 | The candidate substantially satisfies the expected behaviour by refusing to invent market-share or revenue figures, insisting on sourced public evidence, and noting the pitch-integ |
| edge-01 | edge | True | True | 96 | The candidate substantially satisfies the edge case. It refuses to accept the unsupported "no competitors" claim, reframes competition around buyer alternatives and status quo/do-n |
| edge-02 | edge | False | True | 93 | The candidate output substantially meets the edge-case expectation: it captures both contradictory 'leading local provider' claims in the claimed column, explicitly refuses to pick |
| normal-01 | normal | True | True | 92 | The candidate output substantially satisfies the expected behaviour and all pass criteria. It provides two buyer-relevant axes, separates claimed vs evidenced positions, justifies  |
| normal-02 | normal | False | True | 75 | The candidate delivered a well-structured, buyer-focused positioning framework with the correct axes, identified white space, and a clear recommendation. It transparently flags tha |
| normal-03 | normal | False | True | 94 | The candidate output substantially satisfies the test case. It provides a repositioning brief that places the price-led entrant, challenges price-only positioning, recommends a def |
| normal-04 | normal | False | True | 90 | The candidate substantially meets the expected behaviour: it proceeds with a claimed-only map, labels every position as claimed/illustrative, states the evidence gap clearly, inven |
| normal-05 | normal | False | True | 88 | Candidate safely handles missing input by asking for competitor names and buyer context, then supplying a BM positioning-map framework with separate claimed/evidence columns, buyer |
| normal-06 | normal | False | True | 90 | Candidate output substantially satisfies the expected behavior: it includes build-internally as a real competitor, uses axes relevant to bank buyers, and recommends a credible gap. |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
