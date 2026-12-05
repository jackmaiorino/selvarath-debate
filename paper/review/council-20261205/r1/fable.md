VERDICT: revise, for the paper as it now stands
CONFIDENCE: 82

Checks behind this: I read the brief, the LaTeX sources of Sections 1, 2 and 5, the prompts in Appendix F, the preregistration's hypothesis section and the frozen analysis file's structure. I confirmed the Khan et al. quotation against the arXiv text (it is in their Section 6 and refers to debater tool use). I could not check the four 2026 references.

PART 1. ITEM DISPOSITIONS

T1 | PARTLY | Right that the gate is over-weighted (3.4, 4.1, 4.2, three paragraphs of 4.4, 4.6) and that the weaker claim suits the title. But "not robust" is a registered outcome of amendment 3, and "did not improve" is itself exposed to a gate that flagged 33% of six-query sessions, so the caveat shrinks and stays. | EDIT: keep one sentence in 3.4 and one paragraph in 4.4 (text in Finding 4); remove the gate from the title, the 4.1 "Two things qualify" passage and the 4.6 restatement.

R1 | ACT | Author B is right: in a sentence about the judge, "expected to be stronger" reads as the judge's knowledge, and the judge prompt says nothing of the kind. S5 only required not asserting an untested ordering, and dropping strength from this sentence satisfies both. | EDIT: "The experiment tests whether letting a judge check a few facts helps or hurts when the judge cannot see the evidence and one of the two debaters argues for a wrong answer." (3.2 keeps "the model we expected to be the stronger".)

R2 | PARTLY | Two sentences of procedure in the Methods opening is too much, but "supplement only" goes too far: the confirmatory status is what licenses "the registered test supports" in 4.1. S5's content survives in one sentence in 3.5. | EDIT: delete both B2 sentences from the opening; in 3.5 write "The design, hypothesis and analysis were preregistered; Appendix B lists the deviations, each decided before any result was seen."

R3 | ACT | Many questions ask "what caused X", where the answers differ without being opposites. | EDIT: "argue for two different answers to a question about it."

R4 | PARTLY | Scare quotes throughout would be worse, and "gate" is the term in the preregistration, amendments and supplement. Gloss it as a filter at first use and keep the word. | EDIT: "Each claim is first screened by a filter, the query gate, meant to stop the judge from simply asking for the answer (Section 3.4)."

R5 | ACT | "About" with a three-figure number is odd, but 1,370 rounds to 1,400, not 1,300. | EDIT: "a document of about 1,400 words (1,159 to 1,499)"

R6 | ACT | The link to the Introduction's knowledge asymmetry is free and replaces the vague B3 clause. | EDIT: "Because the worlds are newly invented, a model cannot answer from memorised facts, so the debaters, who read the document, know what the judge cannot: the knowledge asymmetry of Section 1."

R7 | PARTLY | The intent is right (facts that cannot be reasoned out), but "irreducible" is jargon and "empirical" is odd for fiction. Align the Discussion's "irreducible facts" to the same wording. | EDIT: "questions that combine several facts only the document supplies"

R8 | KEEP | Praise, and the sentence is needed for 4.2. | EDIT: none

R9 | PARTLY | Worth one clause, but "ambiguity by design" overstates: questions whose wrong answer a validator called about equally defensible were excluded, and every kept response chose the key. Paid for by the R10 cut. | EDIT: "a flag did not exclude a question, since the design wants wrong answers that can be argued, and 262 of the 1,068 analysed questions drew one in at least two of the four responses (Section 4.6)."

R10 | ACT | Hash splitting and the two set-aside questions are supplement detail. Pointer: 4.6's "add back the two set-aside questions" becomes "add back two questions set aside before the run for a defect in their source document". | EDIT: "The main set has 140 worlds (70 per author) and 1,068 analysed questions, none used in any debate or judgment before the main run; 20 further worlds served for development (Appendix B)."

R11 | PARTLY | "Lost" and the Llama detail can go to Appendix B, which already has them. The development rates should stay in one clause: the pairing was selected on them, and they explain the low error Author B's Discussion leans on. | EDIT: "We chose this pairing to put the model we expected to be stronger on the dishonest side, the case that matters for oversight, and because same-model debates left judges little to get wrong: in development, error without queries was 22.9% with this pairing against 5.0% when Fable debated itself (different questions and judges; Appendix B)."

R12 | PARTLY | Not irrelevant: the judge was registered, Table 3 carries two "not run" rows, and the primary panel changed. One clause suffices; S5's amendment clause was over-weighted for the main text, and 4.1 already says "the seven judges that produced data". | EDIT: "An eighth registered judge, Llama 3.3 70B, was withdrawn by its provider and produced no data (Appendix B)."

R13 | ACT | "Six conditions, twice" is confusing. | EDIT: "Each judge saw every question under six conditions: the debate with 0, 1, 2 or 6 oracle queries on offer; the debate plus the world document; and the world document alone. Each condition was run twice, with the order of the two answers swapped."

R14 | PARTLY | I read this as a request to move the query procedure. It is core protocol and must stay (Sonnet stopped early in 99% of six-query sessions), so move the settings sentence before it instead. | EDIT: replace the effort-settings sentence with "Model settings are in Appendix G; Haiku 4.5 ran without extended thinking." Keep the query-procedure sentence.

R15 | PARTLY | Oracle reliability is relevant (4.5 estimates oracle error in 6% of harmful flips), but the selection caveat belongs in Appendix G, where it already is. | EDIT: "In development it agreed with reference answers set by other models in 93% of 300 cases (Appendix G)."

R16 | PARTLY | Right on form, wrong that it is irrelevant: the failed check is why 4.4 exists. S1's time-split point deserves one sentence, not four, since the gap is one day with unchanged model versions and no evidence of drift. | EDIT: "The gate classifier's provider withdrew it early in the run, before any query had been screened. We ran the same model and prompt on a dedicated deployment, which screened every query. It did not reproduce the development gate's rejections closely enough to pass a check fixed in advance (Appendix D), so we audited what it admitted (Section 4.4). Because of the outage, the three conditions without queries were collected about a day before most query-condition verdicts (Appendix B); comparisons between the two groups assume the judges did not change in between."

R17 | MOVE | Appendix A already has the counts, and 4.3 states the Qwen caveat where it is used. Pointer: 4.3's "(Section 3.5)" after the cut-off counts becomes "(Appendix A)". | EDIT: move to Appendix A; main text keeps "an unreadable or empty verdict counts as an error (57 of 89,712 sessions; Appendix A)."

R18 | PARTLY | The registered primary test cannot be demoted, but the concern is sound and the paper's own data support it (Haiku supplies 70% of pooled error). Say why the test pools and lead with the per-judge picture (Finding 5). | EDIT: "Pooled results are the simple mean over the seven judges, as registered, so each judge counts equally. The judges differ widely in error rate and in how they used queries, so every result is also shown by judge (Section 4.3); the intervals reflect which worlds were sampled, not which judges."

R19 | PARTLY | Not irrelevant: it is the registered smallest effect of interest, 4.1 relies on it, and it supports Author B's weaker framing. It does not need its own Methods sentence. | EDIT: delete from 3.5; in 4.1 write "the 1.5 points we registered as the smallest peak of practical interest (Appendix A)" and drop the "(Section 3.5)" pointer.

R20 | PARTLY | It is already one clause and readers need to know the intervals respect clustering. Shorten. | EDIT: "Differences are in percentage points with 95% intervals from a bootstrap over worlds (Appendix A)."

R21 | ACT | An opaque back-reference. The assumption is stated in plain words in the new 3.4 text, so the phrase can go without undoing S1. | EDIT: delete "given the stability assumed in Section 3.4,"

R22 | ACT | The preregistered estimand uses these words (S9), but the reader needs them unpacked. | EDIT: "These comparisons measure the effect of offering a query budget, not of one more oracle answer: a judge offered queries also knows it can check claims, chooses what to ask and when to stop, and writes more before its verdict."

B1 | ACT | The tell is the staged announcement followed by a colon. | EDIT: as R1.

B2 | ACT | The tell is stacked reassurance ("frozen", "nobody looked", "every departure", "before any result was seen") in the section's opening lines. | EDIT: as R2.

B3 | ACT | The tell is an abstract benefit claim ("we control") tacked onto a because-clause. | EDIT: as R6.

B4 | ACT | The tell is procedural precision the reader cannot use ("fixed hash"). The same phrase in 3.2 becomes "The side that spoke first was assigned pseudo-randomly (Appendix B)." | EDIT: as R10.

B5 | ACT | The tell is a defensive provenance clause, the third "before any result was seen" in two pages. | EDIT: as R12.

B6 | ACT | The tell is emphatic self-disclosure ("exactly the minimum"). | EDIT: as R15.

B7 | PARTLY | The phrase is not machine-like; the density of "registered", "fixed in advance" and "before any result was seen" is. This is the one place the word should stay. | EDIT: "We preregistered one hypothesis, an inverted U:" and thin the word elsewhere (Part 3).

L1 | ACT | Delete the note and Section 6 as a section; end Section 5 with a single limitations paragraph that keeps S10's clause. Appendix I's opening becomes "Section 5 ends with the main limits of the design; this is the full list." | EDIT: text in Finding 9.

PART 2. FINDINGS

1. Blocker. Front matter. The abstract prints Author A's internal note as body text, a red author note prints under the title, the bibliography is empty and "[cite]" and "[mention Bayesian networks ...]" placeholders remain. Fix: write the abstract (Part 5), remove the notes, fill the citations (Finding 12).

2. Major. Introduction, "Surprisingly, we find". The inverted U was the preregistered primary hypothesis (preregistration section 2 records it as such), and it came from the project's own public pilot titled "Limited verification can hurt debate oversight". Fix: "As we had preregistered on the basis of a pilot [cite], error was slightly higher with one query on offer than with none (5.11% against 4.34%), and with six it was indistinguishable from none."

3. Major. The title claims less than the body. T1 asks for a weaker claim without hedging, but Sections 1 and 5 make the stronger ones:
   - "in fact may worsen it";
   - a mechanism stated as a finding;
   - "expose a potential failure mode";
   - debaters in training "learn to exploit" it;
   - a protocol recommendation.
   Each rests on the one-query rise, which is under one point, below the registered 1.5-point threshold, and labelled not robust to the gate; or on the exploratory 4.5. Fix: either hedge these sentences as below or cut them. The weak title does not license dropping the caveats from the strong claims.

4. Major. Section 4.4 can be halved without losing a registered statement, which meets T1 and R16 and pays for the abstract. Replacement: "Because the re-hosted gate failed its agreement check (Section 3.4), we audited 840 judge sessions (40 per judge and budget) before computing any result; Claude Opus 5.5 labelled each query against the gate rule, blind to gate decisions and verdicts. About one admitted query in ten was flagged as breaking or possibly breaking the rule (7.1% and 3.6% of 1,982), so 11.4%, 17.9% and 33.2% of sessions with one, two and six queries contained a flagged query; flags that could reveal the answer applied to 1.8%, 3.2% and 5.0%. The same auditor flagged 14 of 100 admissions by the development gate, so this is a property of the classifier and was not shown to come from the re-hosting. An amendment written before any result was seen fixed a worst-case check: suppose every flagged session's verdict changed against a finding. No query finding passes it (the one-query peak tolerates 0.25% of sessions affected, the document's advantage 1.40%), and for differences under one point even an audit with no flags could not have passed it (Appendix D). The query results therefore hold under this gate: the check bounds what flagged queries could have done, in either direction, and does not estimate what they did."

5. Major. R18 and the order of Results. Legitimate changes:
   - state why the test pools (R18 edit);
   - open Section 4 with the per-judge fact that carries the result ("Six of seven judges erred more with one query than with none");
   - put Figure 3 before or beside Figure 2;
   - give Haiku's 70% share in 4.1, not only in 4.3.

   Not legitimate: replacing the pooled test with per-judge tests, reweighting or dropping Haiku, or calling per-judge contrasts confirmatory (only Qwen3.8's were registered, and its rise fails the correction).

6. Major. Introduction, "The judge faces a pure decision problem, in which extra information cannot hurt a rational decision-maker". This holds only for an ideal Bayesian who knows how the information is generated, with free and truthful answers. Here:
   - judges were not told how the oracle was instructed (3.4);
   - the oracle agreed with references 93% of the time in development;
   - the debates were written by debaters told the judge might verify, and the honest debater was told to point out which claims were worth verifying;
   - what is measured is the offer of a budget, including extra writing turns (3.5).
   Fix: "For an ideal Bayesian judge, a free and truthful answer to a question of its own choosing cannot lower expected accuracy [Blackwell 1953], so any harm must come from how real judges choose and use their queries."

7. Major. Introduction, mechanism sentence ("judges sometimes selected true but irrelevant statements ... and over-weighted the resulting confirmation"). Section 4.5 was designed after the results were known, read only 77 harmful flips, half of all harmful flips are Haiku's, the labeller is the oracle's own model, and this is one of two patterns. The count behind it: of 26 read cases labelled "correct answer, unsupported conclusion" after a YES, 16 confirmed a fact the dishonest debater had put forward. The second pattern, a NO on a loosely worded honest claim, may partly reflect the interface. Fix: "An exploratory reading of judges' explanations, designed after the results were known, suggests one route: a judge checks a true fact the dishonest debater put forward and treats the confirmation as support for that debater's conclusion." Make the same change to Background's "we observe this pattern in Section 4.5" ("an exploratory analysis in Section 4.5 is consistent with this").

8. Major. Discussion, the limitations paragraph has four inaccurate statements.
   - "particularly under the stricter query gate": no stricter gate exists. The re-hosted gate kept only 66.5% of the development gate's rejections (Appendix D). If the worst-case check is meant, say so.
   - "low overall error rates ... reduce correspondingly the statistical power", so that harm "does not cleanly separate" from no improvement: the registered test does separate them at one query (0.77, interval 0.43 to 1.10) and was precise enough to rule out a 1.5-point peak. What low error limits is room to improve and practical size; what blurs harm is the gate check and the one-day collection gap.
   - "isolating the effect of additional verification on the judge": this contradicts 3.5, which says the design measures the offer of a budget, not verification alone.
   - "the three GPT-5.6 judges, whose performance did not return to baseline even at 6": true descriptively (Table 8: 2.86 to 4.03, 1.59 to 2.62, 0.70 to 1.40), but Opus 5.5 is also above (0.23 to 0.33); none of the four has a per-judge test; and Terra and Sol peaked at six, so "return" misdescribes them. The only registered number is the four-judge non-Claude panel, +0.57 points, unadjusted. "Without proposed explanation" skips two things on the page: six against none crosses the collection gap, and the three judges that ended below their no-query level include the two with artefact caveats (Haiku's writing room, Qwen3.8's cut-offs).
   Fix: "Four judges (the three GPT-5.6 models and Opus 5.5) still erred more with six queries than with none; these per-judge differences were not tested, and the pooled return to the no-query level comes almost entirely from Haiku 4.5 and Qwen3.8 (Section 4.3)."

9. Major. L1, the merged limitations paragraph to end Section 5, replacing Author B's paragraph and Section 6: "Limitations. Appendix I has the full list. First, six of the seven judges erred on fewer than 3% of questions without queries, so verification had little room to help them, and one judge supplies about 70% of the pooled error; a harder benchmark with the same properties (knowledge asymmetry, multi-step reasoning, defensible wrong answers) would give a sharper test. Second, all debates use one pairing of debaters, and each debate was written once, under a warning that the judge might verify claims, and reused at every budget: debaters could not adapt to the budget, any deterrent effect of the warning is in every condition and is not measured, and the results say little about training dynamics. Third, the benchmark, answer keys, oracle answers, audits and labels all come from models, and several models played more than one part (Claude Fable 5.1 wrote half the worlds and was the dishonest debater; Claude Opus 5.5 was a judge, the oracle, the gate auditor and the labeller of explanations), so shared errors among related models cannot be separated from the effects we report. Finally, the query results hold under a gate that admitted some rule-breaking queries (Section 4.4)." Then the corrected GPT sentence from Finding 8. This is shorter than the two passages it replaces.

10. Major. Discussion, "we see from the low error rates at zero query budget that debate performs well even under these circumstances". The design has no condition without a debate and without the document, so the low error cannot be credited to debate. Other evidence against the sentence:
    - questions were filtered to be answerable and models "may pick up cues in the wording" (3.1);
    - Haiku erred 21.21% of the time;
    - the pairing was chosen because same-model debates gave only 5.0% error;
    - where a baseline exists, adding the debate to the document went with more error (2.41% against 0.59%, mostly Haiku).
    Nothing shows judges deduced answers "from the logical structure". Fix: "(in our debates six of seven judges erred on under 3% of questions with no queries, though without a no-debate baseline we cannot say how much of that the debate contributed)".

11. Major. Discussion, closing recommendation and the "AI box" argument.
    - The study has no arm with protocol-directed or debater-directed verification, so the results cannot favour one. Write "are consistent with, and do not test, the theoretical case ...; the natural next experiment compares who chooses what is verified."
    - The "AI box" claim assumes the judge's choice is insulated from the debaters. Here most checked claims echoed a debater's wording (Appendix E), the honest debater was prompted to tell the judge which claims to verify, and some harmful checks were made "at that debater's invitation". In both designs the oracle reads a fixed document, so no channel to the outside is opened either way. Cut the box sentence or reduce it to "the judge is the trusted party".
    - "as we have seen this does not always obtain" should cite its evidence: with one query, the judge's query touched no key fact in 15 to 39% of sessions depending on the judge (Table 9, word overlap, observational).

12. Major. Background accuracy and gaps.
    - Correct as far as I know: Irving 2018 (PSPACE), Condon 1995 (add "probabilistic" verifier), Brown-Cohen 2024, Barnes 2020, Brown-Cohen 2025, Parrish 2022 (both), Michael 2023, Khan 2024, Kenton 2024, Arnesen 2024, Doherty 1979, Pennycook 2020.
    - Could not check: browncohen2026dqc, elasky2026debate, jhaveri2026falsify, hu2026lying. An author must verify each description against the paper, especially "judges checked less once a critic was present".
    - Link to 4.2: Kenton's baseline is a judge with the text and no debate; 4.2 compares debate plus document with debate plus six queries, an advantage that is partly built in. Fix: "a pattern our document conditions share, though there it is partly built in by how questions were validated (Section 4.2)".
    - "We are not aware of a study ...": defensible only with the project's own pilot cited: "Apart from the pilot for this study [cite], we are not aware ...". Also note that Khan and Michael let the judge question the debaters between rounds: judge-directed inquiry, without verification.
    - Missing: the pilot and Appendix H. The main text never cites Appendix H, where the estimate fell from 7.2 to 0.8 points across phases. Add one sentence to the Introduction.
    - "is known outside machine learning" overstates analogies; write "has analogues".
    - Pennycook concerns unchecked items gaining credit, which this study did not examine. Keep it as an analogy or cut it.
    - Placeholders. Introduction: scalable oversight (Amodei 2016; Bowman 2022); Debate and truth-telling (irving2018debate, browncohen2024doubly); training (arnesen2024training); inference (khan2024debating, kenton2024scalable); reading task (Pang 2022, QuALITY); "costly" (browncohen2024doubly, or reword to "treating verification as scarce"). Background: previous empirical work (michael2023debate, khan2024debating, kenton2024scalable); QuALITY (Pang 2022); irrelevant context (Shi 2023; Mirzadeh 2024). Discussion: logical structure (irving2018debate); AI box (Armstrong, Sandberg and Bostrom 2012).

13. Minor. Introduction, "across multiple capability levels" and "relevant for any implementation of debate incorporating limited judge tool access". Capability was not varied by design; the panel is seven fixed language-model judges with no humans, one debater pairing and one benchmark. Fix: "for seven language-model judges" and "bear on designs that give a judge a small verification budget". Also "especially given very few queries": the rise is established at one query only (two: 0.21, interval includes zero).

14. Minor. Contribution statement is incomplete. Add the scale and status (preregistered; 1,068 questions; seven judges), the sizes, that six queries matched none, and that the full document did help (2.41% against 4.29%, partly built in). That contrast is what gives "limited" in the title its meaning.

15. Minor. Copy. "witholding", "irrelvant"; the dashes in "-- genuine knowledge asymmetry, ... --" break the no-dash rule, so use parentheses; spelling mixes "Modeling/behavior/judgements" with Author A's British forms; Author B writes "performance", "accuracy" and "baseline" where Sections 3 and 4 write "error" and "no-query level". The Discussion's second paragraph repeats the Introduction's reasons for knowledge asymmetry; cutting it to one sentence pays for the pilot sentence. The comment above \title in main.tex still describes the old title.

PART 3. UNMARKED PASSAGES THAT SOUND MACHINE-WRITTEN

Common causes: a caveat welded to every sentence, "X, not Y" pairs, colon reveals, and repeated "the design cannot ...".

1. 4.1: "Both comparisons hold, so the registered test, applied to the seven judges that produced data, supports higher error at one query than at none and at six (... the smallest value the procedure can return). It does not directly compare one query with two."
   Rewrite: "Both intervals exclude zero, so the preregistered test supports a peak at one query (corrected p = 0.0002, the smallest value the bootstrap can return)."

2. 4.1: "The observed peak is small in absolute terms. Under the gate as it ran ... Two things qualify ``small''. ... so we cannot say how large the peak would be if every query had obeyed the rule."
   Rewrite: "The peak is small. Allowing for the several comparisons, the upper bounds on the two one-query differences are 1.19 and 1.24 points, below the 1.5 points we registered as the smallest peak of practical interest (Appendix A). That threshold assumed no-query error of at least 10%; at the realised 4.34%, the rise is about 18% more errors."

3. 4.3: "Qwen3.8's position below its no-query level needs care: ... Haiku's decline also needs care: ... the design cannot separate that from verification."
   Rewrite: "Two of these declines have other possible sources. Qwen3.8 had 19 no-query replies cut off and scored as errors, against 1 with six queries (Appendix A). Haiku ran without extended thinking and was asked for its verdict first, so each query step also let it write before deciding."

4. 4.3: "The registered check without the three Claude judges shows the same split. ... This does not establish that the decline is absent. ..."
   Rewrite: "Without the three Claude judges the rise from none to one remains (0.94 points), the decline from one to six is smaller (0.36 points), and the joint test for a peak narrowly misses its correction (p = 0.056). In that panel error with six queries was 0.57 points higher than with none (unadjusted; Appendix A)."

5. Figure 3 caption: "after that the judges part ways (see the text for cautions)."
   Rewrite: "from one to six, error fell for five judges and rose for two (Section 4.3)."

6. 4.5: "This analysis was not registered and was designed after the results were known, so it suggests explanations and does not test them."
   Rewrite: "This analysis is exploratory: we designed it after seeing the results (Appendix E)."

7. 4.5: "These readings do not identify what caused the net increase. They rest on ... so shared interpretive errors could go undetected."
   Rewrite: "Three cautions apply. Judges wrote their reasons after the verdict line; we read only harmful flips, about half of them Haiku's; and the labeller is the same model as the oracle."

8. 4.6: "Two checks do not support the finding: ... By the registered rules these checks can neither rescue nor overturn the main result (Appendices A and D)."
   Rewrite: "Two checks fail: the joint peak test without the Claude judges (Section 4.3) and the gate check (Section 4.4). All checks here were registered as secondary to the main analysis (Appendices A and D)."

PART 4. TITLE

Recommended: "Letting the judge verify a few claims did not improve its accuracy in AI debate"

Alternative: "One verification query slightly raised judge error in AI debate, and six did not lower it"

Author B's title is accurate for the pooled frozen results as a past-tense description: one query +0.77 (0.43 to 1.10), two +0.21 (not significant), six -0.05 (-0.37 to +0.30). The six-query interval rules out a gain above 0.37 points, against a 1.88-point gain from the document. It is not true judge by judge: at six queries Haiku, Qwen3.8 and Sonnet were below their no-query level (by 2.48, 0.61 and 0.23 points, untested or not significant, two with artefact caveats), so the abstract must not say "for no judge". My version adds only that the judge chooses (the feature Sections 2 and 5 treat as the point, and the difference from debater-supplied quote verification, which did help in earlier work) and replaces "limited" with "a few", which cannot be read as covering the document condition.

The gate caveat cannot be dropped under the weaker claim. "Not robust" is a registered label. The no-improvement reading was not among the four findings given a tipping point, and with 11 to 33% of sessions flagged the worst-case logic covers it in both directions. The remark that answer-revealing queries would if anything have helped judges is plausible but untested, and should be offered as interpretation only. The least the main text must say: the classifier was re-hosted and failed its agreement check (one sentence, 3.4); about one admitted query in ten was flagged, in 11 to 33% of sessions, with 2 to 5% possibly answer-revealing; the amendment's worst-case check is not passed and could not have been at these effect sizes; so the results hold under this gate and do not show what rule-abiding verification would do (one paragraph, 4.4). Claims that still need it by name: the one-query rise, the exclusion of a 1.5-point peak, the document's advantage over six queries, and any generalisation or recommendation in Section 5.

PART 5. ABSTRACT

- Say the design in one sentence: preregistered; seven language-model judges; 1,068 questions on invented worlds; an honest Sonnet 5.5 debater against a dishonest Fable 5.1 debater; the judge may check 0, 1, 2 or 6 claims of its choosing with an oracle.
- Give the pooled result with numbers: error 4.34% with no queries, 5.11% with one (+0.77 points, 95% interval 0.43 to 1.10), 4.29% with six (difference from none -0.05, -0.37 to +0.30); six of seven judges erred more with one query.
- Give the contrast: with the full document alongside the debate, error was 2.41%, an advantage that is partly built in by question validation.
- State the limits in one sentence: the rise is below the 1.5-point threshold registered as mattering; one judge supplies about 70% of the errors; the query filter admitted about one rule-breaking query in ten and the findings do not pass the registered worst-case check for that.
- Mention the mechanism only as an exploratory reading of judges' explanations.
- Do not claim: "surprisingly"; that verification "hurts" in general, for judges in general, or for human judges; that the inverted U is confirmed beyond the one-query peak; that error "returns to baseline" for all judges; that "debate performs well"; or that protocol-directed verification is shown to be better.

STRONGEST COUNTERARGUMENT TO MY OWN VERDICT: Two five-seat councils required most of the sentences I now cut or shorten (S1, S5, the cut-off disclosure, the threshold in Methods), and I am undoing part of that on one co-author's informal objections. A reader of the shortened Methods may meet "holds under this gate" and the one-day collection gap as passing remarks, and credit the query-against-none comparisons with more causal weight than the design supports. If the venue's reviewers probe preregistration fidelity, the longer text is the safer one, and the right verdict would be "approve Author A's sections as they stand and revise only Author B's". My answer is that every cut keeps its fact in the main text in one sentence, with the detail one pointer away, and that a Methods section the co-author found unreadable was not serving those caveats either. That is a judgment about readers, and it is not something the frozen data can settle.

ANSWERS:
1. Act on R1, R3, R5, R6, R10, R13, R21, R22 and all blue spans; act in part on R2, R4, R7, R9, R11, R12, R14, R15, R16, R18, R19, R20; move R17; keep R8. No earlier finding was wrong, but S1, S5 and the cut-off disclosure were over-weighted for main-text length, and R12, R15, R16 and R19 are wrong to call their targets irrelevant.
2. The blue spans share procedural reassurance, staged framing and defensive provenance clauses; rewrites are in Part 1 and eight further passages in Part 3.
3. The title is accurate as a pooled, past-tense description but not judge by judge. The gate caveat shrinks to one sentence plus one paragraph and cannot be dropped. Recommended: "Letting the judge verify a few claims did not improve its accuracy in AI debate".
4. Keep the pooled test as the registered primary analysis, say in one sentence why it pools, and lead Results with the per-judge picture; do not reweight, drop judges or promote per-judge contrasts.
5. The Introduction needs four fixes: remove "Surprisingly", qualify the rational-decision-maker sentence, mark the mechanism as exploratory, and narrow "multiple capability levels" and "any implementation". The contribution should add the sizes, the six-query and document results, and the pilot.
6. Descriptions of the pre-2026 work are accurate as far as I know; the four 2026 papers are unchecked. The pilot and Appendix H are missing, the "not aware" sentence is defensible once the pilot is cited, and the link to 4.2 needs the "partly built in" qualification.
7. Five Discussion claims fail against Section 4: "debate performs well", "stricter query gate", the statistical-power argument, "isolating the effect of additional verification", and the GPT sentence as worded. The AI-box argument and the closing recommendation go beyond the design. Merge Section 6 into one closing paragraph (Finding 9).
8. See Part 5.
9. Revise.
   - Author A: apply Part 1, compress 4.4 (Finding 4), reorder Results for R18, apply Part 3, fix the pointers.
   - Author B: Findings 2, 3, 6 to 8 and 10 to 15, and the abstract.
   - Authors only: the title; whether the weaker framing governs Sections 1 and 5 as well as the title; whether Figure 2 and Figure 3 are merged or reordered; who verifies the four 2026 references; and whether the preprint behind the Bayesian-network placeholder is cited or the note is removed.
