*Note on input truncation:* The prompt ended with `<truncated 36141 bytes>` mid-sentence near the end of Turn 3 (Member C, D1), so I did not receive Turn 3's D2, any subsequent debate turns (or additional tracks, if any), or the closing formatting instructions. Below is my independent Member B ruling on **D1** and **D2** based on the full brief, Materials 1 to 3, and the visible debate record (Turns 1 to 3).

---

# D1. The title: may it say that limited verification "did not improve" judge accuracy?

**VERDICT: NARROW (reject "did not improve"; recommend the question title, with Member E's result-led title as the declarative alternative).**

**Recommended title:**
> Does limited judge-directed verification help AI debate judges?

**Declarative alternative (if the authors prefer a result-led title):**
> AI debate judges made more errors on average with one fact check offered than with none or six

## Reasons

1. **"Did not improve" (and my own Round-1 "no average gain") must be rejected.**
   Member C's Turn-1 concession is right, and I also withdraw `"no average gain"` from my own Round-1 recommended title on Member D's refutation (echoing S6). Pooled error at six queries was 4.29% against 4.34% at zero queries (point estimate -0.05 percentage points, 95% interval -0.37 to +0.30), with no registered equivalence margin. Saying "did not improve" or "no average gain" therefore asserts an absence that is opposite in sign to the six-query point estimate and unestablished by its interval. Without "average" or "pooled", it also misstates the per-judge picture (Haiku 4.5 was 2.48 points lower at six queries, 18.73% against 21.21%, though confounded with extra writing turns).

2. **Ruling on the four title rules debated in Turns 1 to 3:**
   - **Rule 1 (no asserted absence at six queries):** Accepted (consensus).
   - **Rule 2 (any declarative title specifies "average" or "pooled"):** Accepted (consensus).
   - **Rule 3 (no gate wording, and no causal verb or noun for cross-split comparisons):** Accept **Member D's broadened version** (adopted by Member C in Turn 3). Nouns like "gain from" and "cost" smuggle in causal attribution across the one-day collection split just as verbs like "improve" and "raise" do.
   - **Rule 4 (result-led titles must not drop "or six"):** Accept **Members D, E, and A's position** (adopted by Member C in Turn 3). Cutting "or six" drops half of the registered peak test and retains only the leg that largely crosses the collection split, while still failing the zero-flag gate bound (1.06% against a 0.77-point rise).

3. **Why the question title beats both declarative alternatives as the primary recommendation:**
   - **Over Member E's / Member A's result-led titles:** Both result-led titles are factually accurate descriptions of Table 2's pooled registered test. However, all active members agreed that the gate caveat leaves the title. Putting an unhedged result-led headline on the exact finding with the smallest worst-case gate tipping point (0.25% of sessions, registered as **not robust**), where one leg crosses the collection split and 0.79 of the 0.82-point drop in the other leg comes from two confounded judges (Haiku 4.5 and Qwen3.8, while four of seven judges ended above their no-query level at six), pulls directly against Author B's T1 preference ("a weaker claim without hedging"). The question title avoids overclaiming in either direction while keeping Author B's natural phrasing ("limited verification") and leaving the abstract to report the exact numbers, judge divergence, and gate caveat.
   - **Over Member D's non-detection declarative alternative** (`"Average judge error in AI debate was not detectably lower with limited judge-directed verification"`): Technically defensible, but bureaucratic, focused only on cross-split comparisons against zero queries, and awkward beside the statistically supported one-query rise.
   - **If the authors still prefer a declarative title:** Use **Member E's** wording (more natural prose than Member A's verbless noun phrase), paired with Member C's Turn-3 condition that the abstract immediately note both the gate caveat and that Haiku 4.5 and Qwen3.8 supply 0.79 of the 0.82-point drop while four of seven judges remained above baseline at six queries.

---

# D2. The text of Section 4.4

**VERDICT: NARROW (replace all of Section 4.4 with a tighter three-paragraph revision that synthesizes Member C's Turn-1 structure, Member D's Turn-2 repairs, and Members E and A's common-share and upper-bound clarifications).**

## Exact replacement for Section 4.4 (~338 words, down from ~412)

> After the re-hosted gate failed its agreement check (Section 3.4), we audited 840 judge sessions (40 per judge and budget) before computing any result. Claude Opus 5.5 labelled every distinct query sent to the gate classifier against the gate rule, blind to gate decisions and verdicts. Of 1,982 admitted queries, 7.1% were flagged as breaking the rule and 3.6% as possibly breaking it, at much the same rate across budgets, so 11.4%, 17.9% and 33.2% of sessions with one, two and six queries had a flagged admission (Appendix D). The same auditor flagged 14 of 100 sampled admissions of the development gate, on different questions and judges: by this auditor's standard both gates admitted flagged queries, and the audit cannot show whether re-hosting changed the rate.
>
> Before the run resumed or any result was seen, an amendment fixed a worst-case check: it supposes that every session with a flagged admission had its verdict changed against a finding. Assuming a common affected share in each query condition, the tipping points are 0.25% for the one-query peak, 0.31% and 0.93% for ruling out a 1.5-point peak at one and two queries, and 1.40% for the document's advantage over six queries (Table 13). Under the registered rule (using the audit's upper bounds), all four findings are not robust to the flagged queries this gate admitted, even under the narrower category of flags that could reveal the answer (1.8% to 5.0% of sessions; Appendix D). The first three would have failed even with zero flags, since 280 clean sessions per budget still leave a 1.06% upper bound.
>
> This check bounds what flagged admissions could have done, in either direction, without estimating what they actually did. Because it evaluates only findings that held, it gives no verdict on six queries against none, although a third of six-query sessions were flagged. The query results therefore describe verification under this gate and do not by themselves show what verification within the rule would do.

## Adjudication of the contested points in D2

1. **Full-section replacement vs. third-paragraph-only:** Full-section replacement is clearly justified (all four active members converged on it in Turn 2). It trims about 75 words toward the abstract's page budget while preserving every disclosure required by S4, S12, the first council, and Amendment 3.
2. **Registered label "not robust" and exact four-finding scope:** Member C's Turn-1 critique of Member D's earlier wording is right. Amendment 3 evaluates only the four findings in Table 13, so "not robust" attaches to **all four findings**, not loosely to "the query results" or "no query finding".
3. **Common affected share and upper-bound decision rule (Members E, D, and A, Turn 2):** Member E's Turn-2 point is decisive. Juxtaposing Table 13's tipping points with Table 12's 11% to 33% point estimates blurs two different quantities. Explicitly naming the **common affected share in each query condition** and specifying that the registered rule uses **the audit's upper bounds** eliminates that ambiguity in one clause and connects directly to the 1.06% zero-flag upper bound.
4. **Narrower answer-revealing flag category (Members E, D, and A, Turn 2):** Keep one short clause with the 1.8% to 5.0% session rates. Because the broad 11.4% to 33.2% rates include borderline flags (3.6% of queries), readers will ask whether borderline cases drove the robustness failure; noting that all four findings also fail under answer-revealing flags alone (1.8% to 5.0%, every value above Table 13's largest tipping point of 1.40%) answers both that objection and T1 in twelve words.
5. **Zero-flag bound scope:** Confined strictly to the **first three findings** (one-query peak and both 1.5-point peak exclusions), keeping the document contrast tied to measured exposure.
6. **Six queries against none (Member D vs. Member C, Turn 2):** Adopt **Member D's Turn-2 phrasing** ("Because it evaluates only findings that held, it gives no verdict on six queries against none, although a third of six-query sessions were flagged"). Member C's "it is silent" risks implying that six against none is unaffected by the gate, which contradicts Amendment 3, while Member D's earlier "could not certify" invented a hypothetical verdict not in Amendment 3. Member D's Turn-2 sentence states both facts cleanly without overreaching.
7. **Development-gate benchmark (S12):** Retain both the concrete count (`14 of 100`) and the required phrase `by this auditor's standard`, without attributing the rate to the classifier or to re-hosting (since the pilot sample used different questions and judges).
8. **Cross-reference dependency (S4(c) / R19):** Because this Section 4.4 text retains the `0.31%` and `0.93%` tipping points for ruling out a 1.5-point peak at one and two queries, Section 4.1 must keep at least one brief sentence introducing that practical-size check for both one and two queries (matching Material 1's existing `"the upper confidence bounds on the two differences at one query are 1.19 and 1.24 points, and those at two queries are lower (Appendix A)"`) so that Section 4.4's references do not dangle.