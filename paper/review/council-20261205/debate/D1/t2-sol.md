## D1

POSITION: MAINTAIN. “Higher average judge error with one fact check offered than with zero or six in AI debate.”

ARGUMENT: Dropping “or six” would leave the title with only the comparison that largely crosses the collection split. The one-versus-six comparison was collected largely within the same period and is the second leg of the registered peak test. The concentration of that leg in Haiku and Qwen3.8 belongs in the abstract and Results. The title’s two comparisons both use one query as the reference and make no comparison between six and zero. They therefore support no inference about whether individual judges returned to baseline. A question title is also accurate, but C’s proposed rule would exclude a faithful description of the registered pooled result.

IF CONCEDING: No concession.

WHAT WOULD SETTLE IT: Ask readers who see only the title which comparisons it states and whether it implies that most judges returned to baseline. If readers consistently infer a return, use the question title.

NOTHING NEW: NO.

## D2

POSITION: NARROW. Replace Section 4.4 with:

> After the re-hosted gate failed its agreement check (Section 3.4), we audited 840 sessions, 40 per judge and query budget, before running the outcome analysis. Claude Opus 5.5 labelled distinct queries that reached the classifier without seeing gate decisions or verdicts. Of 1,982 admitted queries, 7.1% were flagged as breaking the rule and 3.6% as possibly breaking it. The rate per query was similar across budgets, but the share of sessions with a flagged admission rose from 11.4% at one query to 17.9% at two and 33.2% at six. By the same auditor’s standard, both deployments admitted flagged queries. The development sample used different questions and judges, so it cannot tell us whether re-hosting changed the rate (Appendix D).
>
> An amendment written before the run resumed specified a worst-case check that lets flagged admissions shift verdicts against each finding. Assuming the same affected share in each query condition, the tipping points were 0.25% for the one-query peak, 0.31% and 0.93% for ruling out a 1.5-point peak at one and two queries, and 1.40% for the document’s advantage over six queries. Under the registered rule, all four findings were **not robust**, even using only the narrower category of answer-revealing or unclassified flags. With zero flags in 280 sessions per budget, the upper bound would still be 1.06%, enough to fail the check for the one-query peak and both peak-size exclusions. The check did not assess six queries against none.
>
> The audit measured exposure to flagged queries. Whether they changed any verdicts, and in which direction, remains unknown. The query results describe this gate and leave open what verification within the rule would do.

ARGUMENT: C’s revision still leaves the narrower audit result implicit. The broad flag rates combine clear and borderline cases, so readers could reasonably wonder whether the four failures depend on counting borderline flags. Appendix D answers that directly. One clause preserves that result while leaving the narrower rates in the supplement. Stating the common-share assumption also clarifies why Table 13 gives one tipping point for a contrast that can involve two query conditions.

IF CONCEDING: C’s revised text showed that the whole section can be shortened while preserving the four robustness judgments and the three zero-flag failures. I accept the full-section replacement and leaving the narrower rates in Appendix D.

WHAT WOULD SETTLE IT: Check the two audit definitions and the upper-bound decision rule against Appendix D, Tables 12 and 13, and amendment 3. Check the page count with the abstract in place.

NOTHING NEW: NO.
