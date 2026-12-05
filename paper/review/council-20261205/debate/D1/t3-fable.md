## D1

POSITION: NARROW. I withdraw two things from turn 1: the remedy in my rule 4 (a result-led title stating only the rise against none) and my declarative alternative ("No detectable average gain from ..."). What I still defend:

1. No title asserts an absence at six queries.
2. A declarative title says "average" or "pooled".
3. Member D's wider rule 3: no gate wording and no causal verb or noun ("improve", "raise", "cost", "gain from").
4. Revised rule 4: a result-led title states both legs of the registered peak or leads with no result. If it is used, the abstract's first results sentence says that Haiku and Qwen3.8 supply 0.79 of the 0.82-point fall and that four of seven judges were above their no-query level at six.

Recommended title: "Does limited judge-directed verification help AI debate judges?" Declarative alternative: Member D's "Average judge error in AI debate was not detectably lower with limited judge-directed verification". Result-led alternative: Member E's or Member A's.

ARGUMENT: The challengers' turn-2 arguments, taken together, favour the question title over their own result-led ones.
- **Collection split:** D, E and A are right that the leg against none is the one that largely crosses the split, so my "rise only" remedy kept the leg the design identifies least well.
- **Gate:** D is also right that this leg would fail the gate check even with a clean audit (1.06% against a 0.77-point rise). The joint peak tips at 0.25%.
- **Judges:** the within-period leg is the one that Haiku and Qwen3.8 carry. By D's own Table 8 figures, two of the three GPT-5.6 judges erred slightly more at six than at one.

So each leg of "than with none or six" carries a different caveat, and both carry the registered label "not robust". All members agreed the title carries no gate wording. A result-led title therefore states, unhedged, exactly the finding with the smallest tipping point in Table 13. T1 asks for a weaker claim without hedging, and only a title that asserts no query finding meets that.

D's point 3 applies to non-detection too, since the six-against-none comparison also crosses the split. That is why the declarative title is the alternative and not the recommendation.

IF CONCEDING: Partial. D's point that "gain from" is causal by my own rule 3, and the shared point of D, E and A that dropping "or six" leaves only the cross-period leg.

WHAT WOULD SETTLE IT: The authors' choice between a question and a result-led title. All four members now call both accurate. If they choose result-led, the reader check E and A proposed decides it: if readers of the title alone infer that most judges returned to baseline by six, use the question.

NOTHING NEW: NO

## D2

POSITION: NARROW. I adopt Member D's turn-2 text with four changes. The one text I can accept for Section 4.4:

"Because the re-hosted gate failed its agreement check (Section 3.4), we audited 840 judge sessions (40 per judge and budget) before computing any result. Claude Opus 5.5 labelled every query those sessions sent to the gate classifier against the gate rule, blind to the gate's decisions and the verdicts. About one admitted query in ten was flagged as breaking the rule (7.1% of 1,982) or possibly breaking it (3.6%), at much the same rate at every budget, so 11.4%, 17.9% and 33.2% of sessions with one, two and six queries contained a flagged query (Appendix D). The same auditor flagged 14 of 100 sampled admissions of the development gate, on other questions and judges: by this auditor's standard both gates admitted such queries, and the audit does not show whether the re-hosting changed the rate.

An amendment written before the run resumed, and before any result was seen, fixed a worst-case check: suppose every session with a flagged admitted query had its verdict changed against a finding, and ask what share of sessions, taken to be the same in each query condition, the finding tolerates. That share is 0.25% for the one-query peak, 0.31% and 0.93% for ruling out a 1.5-point peak at one and at two queries, and 1.40% for the document's advantage over six queries, against the 11 to 33% flagged. All four findings fail, even counting only the 1.8 to 5.0% of sessions with a flag that could reveal the answer. The first three would have failed with no flags at all: the registered rule uses the audit's upper bound, and 280 clean sessions per budget still leave one of 1.06%. By that rule these four findings are therefore not robust to the flagged queries this gate admitted. The check bounds what those queries could have done; it does not estimate what they did, or in which direction. It gives a verdict only on findings that held, so it gives none on six queries against none, a comparison the same queries could also have moved. The query results describe verification under this gate and do not by themselves show what verification that stays within the rule would do."

ARGUMENT: I checked D's objection to "silent" against the sources and it holds. Amendment 3, section 3 names the six secondary contrasts as able to "reflect claims that break the rule"; section 5 bounds six against none by the six-query share. `paper/data/amendment3_analysis.json` lists `secondary.pooled_k6_minus_k0`, with shifts of 33.2 points on all flags and 5.0 on answer-revealing flags only.

The same file is a flaw in the other two texts. E's "did not evaluate" and A's "did not assess" six against none are not accurate: the check computed that contrast's bound and returned no tipping point because nothing had held. "Gives no verdict" is the accurate wording.

My four changes to D's text:
- **Six against none:** I replace "although a third of six-query sessions were flagged" with what section 3 says, that the same queries could have moved this comparison. The 33.2% is already in the first paragraph, and "although" hints at the hypothetical verdict E and A rejected.
- **Common share:** "taken to be the same in each query condition" is the assumption E and A asked for, matching Table 13's column heading.
- **Upper bound:** E is right that the registered decision uses upper bounds. Saying so also explains why zero flags still leaves 1.06%.
- **Direction:** "or in which direction" follows E and A. My "bounds ... in either direction" was loose, since the check only moves each finding against itself.

I concede the answer-revealing clause. The JSON confirms all four findings fail under that reading at the estimate and at the upper bound, and the clause answers T1 directly. Moving it out was the wrong cut. The text is about 365 words by my count, uncompiled, against D's stated 348 for its own text and 412 for the current section.

IF CONCEDING: Not a full concession. D's sourced refutation of "silent", and E's and A's point that the narrower-reading result belongs in the text, changed my wording.

WHAT WOULD SETTLE IT: A line-by-line check of this text against Tables 12 and 13, amendment 3 sections 3, 5 and 8, and the four audit readings in `amendment3_analysis.json`. Then a compiled page count with the abstract in place.

NOTHING NEW: NO
