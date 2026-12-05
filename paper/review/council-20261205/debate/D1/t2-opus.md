## D1

POSITION: NARROW. Recommended title, which C now shares: "Does limited judge-directed verification help AI debate judges?" I accept C's rules 1 and 2. I propose changes to rules 3 and 4:
- Rule 3: a declarative title uses no causal wording, whether a verb or a noun ("improve", "raise", "cost", "gain from"). Every comparison with no queries crosses the collection split. A question asserts nothing, so the recommended title passes.
- Rule 4: a result-led title either states the registered peak with both legs ("than with none or six") or leads with no result. It never keeps only the leg against none.
Declarative alternative: "Average judge error in AI debate was not detectably lower with limited judge-directed verification" (C's alternative with rule 3 applied). Result-led alternative: Member E's.

ARGUMENT: Rule 4 cuts the wrong leg, and C's alternative breaks C's own rule 3.
1. The gate gives no reason to cut "or six". Amendment 3, section 5 moves the leg against none by the one-query share alone. With no flags at all, that share could still be 1.06%, which is more than the whole 0.77-point rise. So a clean audit could not have cleared that leg on its own either.
2. The collection split gives a reason to keep "or six". Comparisons with no queries largely cross the split; comparisons among budgets largely do not (Section 3.4). "Or six" is the only leg of the registered test that stays within one period. The breadth C cites for the other leg is also what an untested shift between periods would produce. The three GPT-5.6 judges erred about as often with six queries as with one (4.07 and 4.03, 2.39 and 2.62, 1.36 and 1.40; Table 8), and all were above their no-query levels (2.86, 1.59, 0.70). C's rule 4 would put in the title the leg the design identifies least well. "On average" already covers the fact that two judges supply most of the fall, which Section 4.3 states.
3. C's alternative summarizes only comparisons against none, and "gain from" attributes the missing difference to verification. The second council's D2 listed the noun "cost" as intervention wording, and this case shows why: an untested shift between periods could hide a real gain at six. Descriptive wording keeps the weaker claim T1 asks for at no cost.

IF CONCEDING: Not a concession. I accept rules 1 and 2 and the shared title.

WHAT WOULD SETTLE IT: For rule 4, no-query controls collected alongside the query conditions. The frozen data have none (second council, D2), so no title should rest on the cross-period leg alone. For rule 3, applying C's rule to nouns, as the second council did. After that, the authors choose between a question and a declarative title.

NOTHING NEW: NO

## D2

POSITION: NARROW. I adopt C's turn-1 text with three repairs: "the sessions in each query condition", the answer-revealing clause, and the sentence on six queries against none. Exact replacement for Section 4.4:

"Because the re-hosted gate failed its agreement check (Section 3.4), we audited 840 judge sessions (40 per judge and budget) before computing any result. Claude Opus 5.5 labelled every query those sessions sent to the gate classifier against the gate rule, blind to the gate's decisions and the verdicts. About one admitted query in ten was flagged as breaking the rule (7.1% of 1,982) or possibly breaking it (3.6%), at much the same rate at every budget, so 11.4%, 17.9% and 33.2% of sessions with one, two and six queries contained a flagged query (Appendix D). The same auditor flagged 14 of 100 sampled admissions of the development gate, on other questions and judges: by this auditor's standard both gates admitted such queries, and the audit does not show whether the re-hosting changed the rate.

An amendment written before the run resumed, and before any result was seen, fixed a worst-case check: suppose every session with a flagged admitted query had its verdict changed against a finding, and ask what share of the sessions in each query condition a finding tolerates. That share is 0.25% for the one-query peak, 0.31% and 0.93% for ruling out a 1.5-point peak at one and at two queries, and 1.40% for the document's advantage over six queries, against the 11 to 33% flagged. All four findings fail, even counting only the 1.8 to 5.0% of sessions with a flag that could reveal the answer, and the first three would have failed with no flags at all: 280 clean sessions per budget still leave an upper bound of 1.06%. By the registered rule these four findings are therefore not robust to the flagged queries this gate admitted. The check bounds what those queries could have done, in either direction, and does not estimate what they did. It tests only findings that held, so it gives no verdict on six queries against none, although a third of six-query sessions were flagged. The query results describe verification under this gate and do not by themselves show what verification that stays within the rule would do."

ARGUMENT: The registered sources contradict C's "it is silent on six queries against none".
- Amendment 3, section 3 says the six secondary contrasts, six against none among them, "can reflect claims that break the rule as well as permissible verification".
- Section 5 bounds that contrast by the six-query share.
- paper/data/amendment3_analysis.json lists it ("secondary.pooled_k6_minus_k0", status "not held"). Its worst-case shift is 33.2 points at the audit's estimate, and 5.0 points counting only answer-revealing flags. Its interval runs only from 0.37 lower to 0.30 higher.

The check gives no verdict there because there was no finding to lose, not because the contrast is outside its reach. C says this fact matters once the title's answer rests on finding no difference at six. "Silent" invites a reader to take that answer as untouched by the gate, which is the opposite of what section 3 says. My sentence states the fact without a hypothetical verdict.

Two smaller repairs:
- "What share of such sessions the finding tolerates" reads as a share of the flagged sessions. Table 13's column is "Common affected share in each query condition", and I restore that scope.
- The answer-revealing rates are the one loss C names, and they support a registered statement: Appendix D says each finding is lost "under each of the four audit readings". The smallest answer-revealing rate (1.8%) is above the largest tipping point (1.40%). So one clause answers T1's "the gate is not really that important", and the reader does not have to trust the borderline category.

I accept C's other points:
- "these four findings" is the registered scope; my "the query results" overreached.
- "could not certify" was a hypothetical verdict.
- my "rule-breaking" glossed over the borderline flags.

Length: 348 words by my count, against 319 for C's text and 412 for the current one.

IF CONCEDING: On my own composite, yes. C's reading of amendment 3, section 5 made me drop it for C's text: the label attaches to claims that held, and the check has no procedure for a contrast that was not rejected.

WHAT WOULD SETTLE IT: For the sentence on six queries against none, amendment 3, sections 3 and 5, and the "secondary.pooled_k6_minus_k0" entries in amendment3_analysis.json. For the share, Table 13's column heading. For the answer-revealing clause, Appendix D's sentence on the four audit readings.

NOTHING NEW: NO
