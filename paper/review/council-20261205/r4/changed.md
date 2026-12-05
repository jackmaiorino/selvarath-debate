# Entries changed after the round-3 sign-off (final texts)

Each entry below is the consolidated text with the round-3 amendments applied. Where members' amendments differed,
the clerk joined them without adding content; the source of each change is given. Entries not listed here were
accepted by all four members in round 3 as consolidated, or are recorded as ties (I2, I10, III1: two members prefer
each option and all four accept every option).

I4 (Figure 1 caption). "Two debaters read a fictional world document and argue for different answers to a question
about it. In the four budget conditions, the judge starts with the question, the two answers and the debate."
(Members A and E: "sees only" was wrong for query conditions, where the judge also sees oracle replies.)

I12 (why this pairing). Main text: "We put Fable on the dishonest side to test the case that matters for oversight, a
dishonest debater we expected to be stronger; in development, judges made more errors with this pairing than when
Fable debated itself (Appendix B)." Then "The dishonest side also ran at a higher effort setting with twice the output
limit (Appendix G), so the study does not rank the two models." (Join of the consolidated text with Member A's "to
test a setting where we expected the dishonest debater to be stronger"; Member E's "because we expected it to be
stronger" carries the same content.) Appendix B, replacing the sentence that said "quoted there": "Error without
queries was 22.9% with Sonnet 5.5 honest against Fable 5.1, and 5.0% when Fable debated itself. These world-weighted
rates come from 40 development questions judged without queries by three judges; of the 56 errors behind the 22.9%,
38 were Llama 3.3 70B's, 17 Haiku 4.5's and 1 Luna's." (Members C and D: once Section 3.2 drops the rates, Appendix B
must say which rate belongs to which pairing.)

I17 (outage paragraph), first sentence only changed: "After the provider withdrew the gate classifier, a dedicated
deployment of the same model and prompt made every main-run classifier decision." (Member E: "screened every main-run
query" overstated the deployment's role, since mechanical checks could reject a query before it reached the
classifier.) The rest as consolidated: "It failed a check, fixed in advance, of its agreement with the development
gate (Appendix D), so we audited what it admitted (Section 4.4). The outage also split the run in time: the three
conditions without queries finished first, and most query-condition verdicts came about a day later (Appendix B). A
difference between a query condition and one without queries, such as one query against none, could therefore partly
reflect a change in the judges between the two periods, which we could not test; comparisons among query budgets
mostly fall within the later period."

I23 (end of Section 3.5). "We compare budgets offered. When offered queries, judges saw their budget, could stop
immediately and had extra opportunities to write before deciding. The comparison cannot isolate the effect of a
single oracle reply." (Member E: in the no-query conditions there is no budget to see.)

II1 (Section 4.4, the whole section). Member C's turn-3 text with Member D's two changes ("sessions offered ... had a
flagged admitted query"; "(Table 13)") and Member A's three (one sentence for the robustness verdict at the audit's
upper bounds; the duplicate "By that rule" sentence removed; the six-against-none sentence restated):
"Because the re-hosted gate failed its agreement check (Section 3.4), we audited 840 judge sessions (40 per judge and
budget) before computing any result. Claude Opus 5.5 labelled every query those sessions sent to the gate classifier
against the gate rule, blind to the gate's decisions and the verdicts. About one admitted query in ten was flagged as
breaking the rule (7.1% of 1,982) or possibly breaking it (3.6%), at much the same rate at every budget, so 11.4%,
17.9% and 33.2% of sessions offered one, two and six queries had a flagged admitted query (Appendix D). The same
auditor flagged 14 of 100 sampled admissions of the development gate, on other questions and judges: by this
auditor's standard both gates admitted such queries, and the audit does not show whether the re-hosting changed the
rate.
An amendment written before the run resumed, and before any result was seen, fixed a worst-case check: suppose every
session with a flagged admitted query had its verdict changed against a finding, and ask what share of sessions,
taken to be the same in each query condition, the finding tolerates. That share is 0.25% for the one-query peak, 0.31%
and 0.93% for ruling out a 1.5-point peak at one and at two queries, and 1.40% for the document's advantage over six
queries (Table 13), against the 11 to 33% flagged. At the audit's upper bounds, all four findings are therefore not
robust to the flagged queries this gate admitted, even counting only the 1.8 to 5.0% of sessions with a flag that
could reveal the answer (Appendix D). The first three would have failed with no flags at all: the registered rule
uses the audit's upper bound, and 280 clean sessions per budget still leave one of 1.06%. The check bounds what those
queries could have done; it does not estimate what they did, or in which direction. It also bounded how far flagged
queries could shift six queries against none, but that comparison had no supported difference to reassess and so has
no tipping point. The query results describe verification under this gate and do not by themselves show what
verification that stays within the rule would do."

II2 (Section 4.1). (a) to (c) as consolidated. (d) Member A's wording, answering Member E's objection that two
ordinary intervals excluding zero is not the registered decision rule: "The registered test supports higher error
with one query than with both none and six (corrected p = 0.0002, the smallest value the procedure can return). It
does not directly compare one query with two." (e) Member D's paragraph, which keeps the I20 sentence that the
consolidated (e) would have deleted, with "required ... in development" for "expected" and no "baseline" (Members C,
D, E, A): "The observed peak is small in absolute terms: the data rule out a peak as large as 1.5 points at either one
or two queries, the smallest peak we registered as of practical interest (Appendix A). That threshold was set when the
design required pooled no-query error of at least 10% in development; at the no-query rate of 4.34%, the 0.77-point
rise is about 18% more errors. Ruling out a larger peak depends on the gate as well (Section 4.4)."

II3 (d) (Section 4.3, no-Claude panel). Member D's wording (Members A and E gave the same content): "Without the three
Claude judges the rise from none to one is still supported (0.94 points), the decline from one to six is smaller (0.36
points), and the joint test for a peak does not pass its correction (corrected p = 0.056)." (a), (b), (c), (e) as
consolidated.

II4 (Section 4.5). (a), (b) as consolidated. (c) Join of Members D and A: "These readings do not identify what caused
the net increase. They rest on judges' stated reasons, which the format asked for after the verdict line; we read only
harmful flips, and Haiku supplied about half of all 331; and the labeller is the same model as the oracle, so shared
interpretive errors could go undetected." (d) dropped (all four: Appendix H does not describe the pattern, and the
pilot's oracle channel had a bug that delivered NOT ADDRESSED as NO).

II5 (b) (Section 4.6). Join of Member D's "As registered" and Member E's objection that the gate check came from an
amendment: "By the registered rules, including the amendment that added the gate check before any result was seen,
these checks are reported beside the main result and do not change it (Appendices A and D)." (a) as consolidated.

II6 (b) (Appendix E note). Member A's wording: "World authors were instructed to include true material irrelevant to
the questions and to write wrong answers that would seem plausible on a selective reading. The prompts allowed wrong
answers to cite true facts. We did not estimate how often this pattern would arise with other question designs."
(a), (c) to (e) as consolidated.

II7 (vocabulary and numbers). Member E's wording: "Use query, budget, no-query and error consistently for this
experiment. Preserve the terminology of cited work when describing its measures. Use generated macros for frozen
numerical results wherever available, and check remaining quantities against their source."

III2 (abstract advice). Item 1: "through a gate that screens out requests for the answer" becomes "after a gate
screens each claim against a rule barring direct requests for the answer" (all four: the audit shows the screening
was imperfect). Item 5 becomes "The limits in one sentence: about one admitted query in ten was flagged as breaking or
possibly breaking the gate rule, and all four findings tested by the registered worst-case check (the one-query peak,
the exclusion of a 1.5-point peak at one and at two queries, and the document's advantage over six queries) fail it;
comparisons with the no-query conditions cross a one-day collection split." (all four: the label attaches to the four
tested findings). Added to item 2 (Member A): give the budget contrasts first and the judge split right after.

III3 (merged limitations). Three changes (Members A, D, E): the first sentence becomes "Without queries, six of the
seven judges had error rates below 3%, which left verification little room to help them, and Haiku 4.5 supplies about
70% of pooled no-query error; a harder benchmark with the same properties (knowledge asymmetry, multi-step reasoning,
plausible wrong answers, facts found only in the document) would give a sharper test." (error is over judgments in
two answer orders, not a share of questions); "debaters trained against one" becomes "debaters trained against such
a judge"; and "The query results hold for a gate that admitted some rule-breaking queries (Section 4.4)" becomes "By
the registered worst-case check, the four query findings it tested are not robust to the rule-breaking queries the
gate admitted (Section 4.4)" ("hold for" read as the opposite of the registered label; the label attaches to the four
findings).

J2 (advice). Added (Members C and D): cite the pilot as the source of the prediction and of the hypothesis, never as
evidence for the mechanism. Appendix H does not describe the mechanism, the project's records withdrew the pilot's
mechanism shares because a bug delivered NOT ADDRESSED to judges as NO, and the Introduction's "true but irrelevant
... over-weighted" restates a pilot-era hypothesis, not what Section 4.5 reports.

J8 (advice). Member A's wording: "Condon et al. showed that a randomized verifier can check a suitably constructed
debate by reading a constant number of bits. Brown-Cohen et al. gave protocols that use a constant number of queries
to a human-judgment oracle under stated assumptions. A later result characterizes PSPACE/poly by logarithmic query
complexity, with some functions requiring that many queries. These protocols specify how the verifier selects
queries, and that selection can be adaptive. Here, a language-model judge chooses which factual claims to check."

J10 (advice). Member A's wording: "The interface automatically checked quotations supplied by debaters against the
source text. Turn or quotation limits constrained how much text they could reveal, and judges could ask debaters for
evidence in interactive settings. Here, judges chose claims to send to the oracle, subject to a rule designed to
block requests for the answer."

J11 (advice). Member E's wording (Member C made the same two points: the comparison is descriptive, and 4.34% is
reported in Section 4.1 and Table 1): "Kenton et al. found that judges given the article directly scored highest on
their extractive tasks. We saw the same ordering descriptively: error was 0.59% with the document alone and 4.34% with
debate alone (Table 1, Appendix A). Our selection procedure favoured questions answerable from the document."

J12 (advice). Member A's wording, answering Member E's objection that "Apart from our own pilot" ignores the later
phases: "Apart from earlier phases of this project, including the public pilot that motivated our hypothesis, we are
unaware of another empirical debate study that varied the number of source checks a judge could initiate."

J14 (advice). Member A's wording (denominator fix): "Without queries, six of our seven judges had error rates below
3%. We did not include a condition without either the debate or the document, so we cannot determine how much the
debate contributed."

J15 (advice). "would produce such a pattern, as would an effect" becomes "could produce such a pattern, as could an
effect" (Member C).
