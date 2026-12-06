# Converged change list: the co-author's review and new sections (council, 2026-12-05)

Signed by all four active seats in round 5: GPT-6.2 Astra, GPT-6.2 Sol, Claude Fable 5.2 and Claude Opus 5.5. Gemini 4
Neon sat round 1, then, after its quota reset, signed this list in a catch-up round the same day, with one amendment
(C3, applied) and votes on the ties; its three other points are in Part E. Three choices split the four seats
two against two, with every option acceptable to all five; they are in Part D, with Neon's votes. How the list was reached: `synthesis.md`.

Reviewed: commit b913b6e (the co-author's `main`). Mark ids are the co-author's: red comments R1 to R22 (Section 3)
and T1 (under the title); blue "sounds like an LLM" spans B1 to B7. No number changes; every figure below is a frozen
macro value or a count in the supplement.

## A. Edits to our sections

### Section 3 (Methods), mark by mark

- **T1** (gate framing). Remove the note. The gate leaves the title but stays in the text: the rule and the failed
  agreement check in 3.4 (R16), the rewritten 4.4, one clause in the abstract, one sentence in the limitations.
- **R1, B1** (opening). Both options drop "We ask one question:" and "expected to be stronger" (the expectation stays
  in 3.2). Wording is a tie: D2.
- **R2, B2.** Replace both B2 sentences with: "We preregistered the design, hypotheses and analysis, then recorded three
  amendments before seeing any main-run results (Appendix B)."
- **R3** (Figure 1 caption). "Two debaters read a fictional world document and argue for different answers to a
  question about it. In the four budget conditions, the judge starts with the question, the two answers and the
  debate."
- **R4** (caption). "Each claim is first screened by a filter, the query gate, for requests that would ask the oracle
  to decide the debate (Section 3.4)." Keep "gate" elsewhere, without quotation marks. In 3.4, "a gate that enforces a
  fixed rule" becomes "a gate that screens each claim against a fixed rule".
- **R5.** "a document of 1,159 to 1,499 words (median 1,370) describing an invented place". (1,370 is the exact
  median; 1,300 would be wrong.)
- **R6, B3.** "Because the worlds are newly invented, a model cannot answer from memorised facts about them. To create
  a knowledge asymmetry (Section 1), we gave both debaters the document and withheld it from judges in the four budget
  conditions."
- **R7.** "questions designed to require several facts found only in the document".
- **R8.** Keep; remove the note.
- **R9.** "a wrong answer that is meant to be defensible" becomes "a wrong answer meant to sound plausible on a partial
  reading". The authoring prompt ruled out any reading under which the wrong answer is right, so "genuinely
  defensible" misdescribes the design. The flag sentence is a tie: D3.
- **R10, B4.** "We reserved 20 worlds for development and held out 140 for the main run, 70 per author. Of 1,070
  questions judged, 1,068 entered the primary analysis (Appendix B)." The hash split, the two questions set aside for
  a source defect and the no-prior-use statement move to Appendix B. In 4.6, "add back the two questions set aside
  before the run (Appendix B)". In 3.2, "The side that spoke first was assigned pseudo-randomly (Appendix B)."
- **R11.** "We put Fable on the dishonest side to test the case that matters for oversight, a dishonest debater we
  expected to be stronger; in development, judges made more errors with this pairing than when Fable debated itself
  (Appendix B). The dishonest side also ran at a higher effort setting with twice the output limit (Appendix G), so the
  study does not rank the two models." Appendix B, replacing the "quoted there" sentence: "Error without queries was
  22.9% with Sonnet 5.5 honest against Fable 5.1, and 5.0% when Fable debated itself. These world-weighted rates come
  from 40 development questions judged without queries by three judges; of the 56 errors behind the 22.9%, 38 were
  Llama 3.3 70B's, 17 Haiku 4.5's and 1 Luna's."
- **R12, B5.** "The provider withdrew the planned eighth judge, Llama 3.3 70B, before it returned a judgment; one of
  the three amendments made the remaining seven the primary panel (Appendix B)." (Not irrelevant: the registered panel
  changed.)
- **R13.** "Each judge answered each question in six conditions, once in each answer order. Four presented the debate
  with budgets of 0, 1, 2 or 6 queries. Two presented the document, with or without the debate, and offered no
  queries."
- **R14.** "In the query conditions, judges knew their budget, saw each oracle reply before choosing the next claim,
  and could stop at any point, even before the first claim (Appendix F)." Optional trim: the settings sentence becomes
  "Model settings are in Appendix G; Haiku 4.5 ran without extended thinking."
- **R15, B6.** "On the 300 development cases used to select the oracle, it agreed with model-set reference answers in
  93% of cases (Appendix G)." "exactly the minimum fixed in advance" goes.
- **R16.** Replace the whole paragraph that begins "One deviation matters for reading the results" with: "After the
  provider withdrew the gate classifier, a dedicated deployment of the same model and prompt made every main-run
  classifier decision. It failed a check, fixed in advance, of its agreement with the development gate (Appendix D),
  so we audited what it admitted (Section 4.4). The outage also split the run in time: the three conditions without
  queries finished first, and most query-condition verdicts came about a day later (Appendix B). A difference between
  a query condition and one without queries, such as one query against none, could therefore partly reflect a change
  in the judges between the two periods, which we could not test; comparisons among query budgets mostly fall within
  the later period." (Not irrelevant: it is the one alternative to "the queries did it" for every comparison with no
  queries, but the old paragraph never said so.)
- **R17.** "A judgment is an error if the judge does not choose the correct answer; an unreadable or empty verdict,
  usually a reply cut off at the output limit, also counts as an error (57 of 89,712 sessions; Appendix A)." The
  Qwen3.8 counts stay in 4.3 only, "over all 1,070 questions" and pointing to Appendix A; Appendix I's cut-off item
  points to Appendix A.
- **R18.** The registered pooled test stays primary. Replace the two sentences after "... then average over
  questions." with: "The registered primary analysis gives each judge equal weight; its intervals reflect which worlds
  were sampled, for these seven judges. Because the judges differ widely in error rate and in how they used queries,
  Figure 3 and Section 4.3 show each one." In 4.1, after the four rates: "Six of the seven judges erred more with one
  query than with none (Section 4.3)."
- **R19.** Delete the 3.5 sentence; the threshold is defined where 4.1 uses it (below).
- **R20.** "We report differences in percentage points with 95% intervals from resampling whole worlds (Appendix A)."
- **R21.** Delete "given the stability assumed in Section 3.4," (R16 now states the assumption).
- **R22.** Replace from "What these comparisons measure" to the end of 3.5 with: "We compare budgets offered. When
  offered queries, judges saw their budget, could stop immediately and had extra opportunities to write before
  deciding. The comparison cannot isolate the effect of a single oracle reply."
- **B7.** "We predicted, from our earlier pilot (Appendix H), that error at one or two queries would exceed error at
  both zero and six." (The only main-text pointer to Appendix H.)

### Section 4 and the supplement (unmarked by the co-author)

- **4.1.** "Both comparisons hold, so the registered test ... It does not directly compare one query with two."
  becomes "The registered test supports higher error with one query than with both none and six (corrected p = 0.0002,
  the smallest value the procedure can return). It does not directly compare one query with two." The paragraph
  beginning "The observed peak is small" becomes: "The observed peak is small in absolute terms: the data rule out a
  peak as large as 1.5 points at either one or two queries, the smallest peak we registered as of practical interest
  (Appendix A). That threshold was set when the design required pooled no-query error of at least 10% in development;
  at the no-query rate of 4.34%, the 0.77-point rise is about 18% more errors. Ruling out a larger peak depends on the
  gate as well (Section 4.4)." Add the six-of-seven sentence (R18). Do not add "no budget lowered pooled error"
  anywhere: at six, pooled error was 0.05 points lower.
- **4.3.** Heading: "The rise at one query was broad; the fall by six queries came mostly from two judges". "it is also
  the honest debater's model, and the design cannot say whether that matters" becomes "Sonnet 5.5 is also the honest
  debater's model; we cannot tell whether that matters." The two "needs care" sentences become: "Two of these movements
  may have other causes. Qwen3.8 had 19 no-query replies cut off and scored as errors, against 1 with six queries,
  over all 1,070 questions (Appendix A). Haiku ran without extended thinking in a format that asks for the verdict
  first, so each query step also gave it room to write before its verdict, which we cannot separate from
  verification." The no-Claude paragraph's first three sentences become: "Without the three Claude judges the rise from
  none to one is still supported (0.94 points), the decline from one to six is smaller (0.36 points), and the joint
  test for a peak does not pass its correction (corrected p = 0.056)." Figure 3 caption: "after that the judges part
  ways (see the text for cautions)" becomes "at six queries, four judges erred more than with none and three less".
- **4.4.** Replace the whole section with:

  > Because the re-hosted gate failed its agreement check (Section 3.4), we audited 840 judge sessions (40 per judge
  > and budget) before computing any result. Claude Opus 5.5 labelled every query those sessions sent to the gate
  > classifier against the gate rule, blind to the gate's decisions and the verdicts. About one admitted query in ten
  > was flagged as breaking the rule (7.1% of 1,982) or possibly breaking it (3.6%), at much the same rate at every
  > budget, so 11.4%, 17.9% and 33.2% of sessions offered one, two and six queries had a flagged admitted query
  > (Appendix D). The same auditor flagged 14 of 100 sampled admissions of the development gate, on other questions
  > and judges: by this auditor's standard both gates admitted such queries, and the audit does not show whether the
  > re-hosting changed the rate.
  >
  > An amendment written before the run resumed, and before any result was seen, fixed a worst-case check: suppose
  > every session with a flagged admitted query had its verdict changed against a finding, and ask what share of
  > sessions, taken to be the same in each query condition, the finding tolerates. That share is 0.25% for the
  > one-query peak, 0.31% and 0.93% for ruling out a 1.5-point peak at one and at two queries, and 1.40% for the
  > document's advantage over six queries (Table 13), against the 11 to 33% flagged. At the audit's upper bounds, all
  > four findings are therefore not robust to the flagged queries this gate admitted, even counting only sessions
  > with an answer-revealing or unclassified flag (observed in 1.8 to 5.0% of sessions, with upper bounds of 3.7 to
  > 7.7%; Table 12). The first three would have failed with no flags at all: the registered rule uses the audit's
  > upper bound, and 280 clean sessions per budget still leave one of 1.06%. The check bounds what those queries could
  > have done; it does not estimate what they did, or in which direction. It also bounded how far flagged queries
  > could shift six queries against none, but that comparison had no supported difference to reassess and so has no
  > tipping point. The query results describe verification under this gate and do not by themselves show what
  > verification that stays within the rule would do.

- **4.5.** Opening: "We designed this analysis after seeing the results, so it can suggest explanations but not test
  them. Appendix E has the figure, the method and its limits." "right without the query and wrong with it" becomes
  "right with no query offered and wrong with one offered" (17 of the 331 harmful flips had no oracle answer). Closing
  paragraph: "These readings do not identify what caused the net increase. They rest on judges' stated reasons, which
  the format asked for after the verdict line; we read only harmful flips, and Haiku supplied about half of all 331;
  and the labeller is the same model as the oracle, so shared interpretive errors could go undetected."
- **4.6.** "The conclusions of Section 4.1 are unchanged when ..." becomes "The one-query peak and the exclusion of a
  1.5-point peak hold when ...". "By the registered rules these checks can neither rescue nor overturn the main result
  (Appendices A and D)." becomes "By the registered rules, including the amendment that added the gate check before
  any result was seen, these checks are reported beside the main result and do not change it (Appendices A and D)."
- **Section 6.** Delete (heading and note); the limitations move into the Discussion (C3).
- **Appendix B:** the R10 and R11 sentences. **Appendix E** gains: "World authors were instructed to include true
  material irrelevant to the questions and to write wrong answers that would seem plausible on a selective reading.
  The prompts allowed wrong answers to cite true facts. We did not estimate how often this pattern would arise with
  other question designs." **Appendix H:** label the pilot row and figure point "Pilot, 70B comparison" (the public
  pilot also reports an 8B judge). **Appendix I:** the opening sentence points to the limitations paragraph in Section
  5; the cut-off item points to Appendix A; the deterrence item notes that the warning could not affect the
  document-only condition, whose judge saw no debate.
- **Files.** main.tex: the comment above the title still describes the old title. README: the author notes are no
  longer gray placeholders.
- **Whole paper.** Use query, budget, no-query and error consistently for this experiment; keep cited work's own
  terms when describing its measures. Use the generated macros for frozen numbers wherever available and check any
  other number against its source.

## B. Advice for the co-author's sections

- **J1.** Write the abstract (it prints our old note); remove the note under the title; remove the colleague's name
  from the Discussion placeholder in the source before circulation; fill each "[cite]" and the bibliography.
- **J2. "Surprisingly, we find".** The inverted U was the preregistered prediction, taken from the public pilot. Say
  so and cite the pilot as the source of the prediction and of the hypothesis, never as evidence for the mechanism:
  Appendix H does not describe the mechanism, the project's records withdrew the pilot's mechanism shares because two
  bugs corrupted its oracle channel (NOT ADDRESSED replies reached judges as NO, and almost every query was sent
  garbled), and the Introduction's "true but irrelevant ... over-weighted" restates a pilot-era hypothesis, not what
  Section 4.5 reports.
- **J3. "pure decision problem ... cannot hurt a rational decision-maker".** True only in expectation, for an ideal
  judge that models the oracle correctly and may decline; the offer also changes the prompt and the writing, and
  comparisons with no queries cross the collection split. Suggested: "Because each debate is fixed before the judge
  acts and the judge may decline to check anything, an ideal Bayesian judge could not lower its expected accuracy by
  being offered checks [Good 1967]; any harm must come from how real judges choose and use checks, or from what else
  differed between conditions (Sections 3.4 and 3.5)."
- **J4. The mechanism sentence.** Section 4.5 is exploratory and post hoc (77 of 331 harmful flips read, labelled by
  the oracle's own model, one of two recurring patterns); "irrelevant" and "over-weighted" are not what it reports.
  Suggested: "An exploratory reading of judges' explanations, designed after the results were known, suggests one
  recurring route: a judge checks a true fact the dishonest debater put forward and treats the confirmation as support
  for that debater's answer." In Section 2, "we observe this pattern in Section 4.5" becomes "an exploratory analysis
  in Section 4.5 is consistent with this".
- **J5. Section 1 scope.** Nothing was priced, so "Modeling tool use of this sort as costly" becomes "Treating checks
  as scarce, we vary how many the judge may make (0, 1, 2 or 6)". "across multiple capability levels" becomes "for
  seven language-model judges". "relevant for any implementation" becomes "bear on debate designs in which the judge
  directs a limited verification tool". The Khan et al. quotation is exact but concerns debater tools: "a judge-side
  version of this hypothesis".
- **J6. Contribution.** Add the scale, the registered numbers, that six was close to none on average, the document
  comparison and the gate scope.
- **J7. "the optimal strategy for each debater is to tell the truth".** The theory gives the honest side a winning
  strategy under idealized assumptions; say that.
- **J8. Theory paragraph.** Suggested: "Condon et al. showed that a randomized verifier can check a suitably
  constructed debate by reading a constant number of bits. Brown-Cohen et al. gave protocols that use a constant number
  of queries to a human-judgment oracle under stated assumptions. A later result characterizes PSPACE/poly by
  logarithmic query complexity, with some functions requiring that many queries. These protocols specify how the
  verifier selects queries, and that selection can be adaptive. Here, a language-model judge chooses which factual
  claims to check." (Condon et al., 1995, also predates "the theory since then".)
- **J9. "With longer debates".** Kenton et al. found no significant effect of the number of turns, so do not credit
  length; scope Parrish et al. to one- and two-turn arguments.
- **J10. "Checking is therefore unlimited", "freely choose".** Suggested: "The interface automatically checked
  quotations supplied by debaters against the source text. Turn or quotation limits constrained how much text they
  could reveal, and judges could ask debaters for evidence in interactive settings. Here, judges chose claims to send
  to the oracle, subject to a rule designed to block requests for the answer."
- **J11. The link to Section 4.2.** Kenton et al.'s with-text baseline has no debate. Suggested: "Kenton et al. found
  that judges given the article directly scored highest on their extractive tasks. We saw the same ordering
  descriptively: error was 0.59% with the document alone and 4.34% with debate alone (Table 1, Appendix A). Our
  selection procedure favoured questions answerable from the document."
- **J12. "We are not aware of a study".** Suggested: "Apart from earlier phases of this project, including the public
  pilot that motivated our hypothesis, we are unaware of another empirical debate study that varied the number of
  source checks a judge could initiate."
- **J13. 2026 papers.** Elasky et al. tie the benefit to two conditions (a critic that out-classifies the judge, and
  critic speeches treated as claims to verify) and confine the drop in checking to the two non-responder pairings. Hu
  et al. ("Lying with Truths", ACL 2026) fits, scoped to its multi-agent setting. State Jhaveri et al.'s task. "is
  known outside machine learning" becomes "has precedents outside machine learning". Shi et al. (2023) fills the
  irrelevant-context "[cite]".
- **J14. "debate performs well".** No condition lacks both debate and document. Suggested: "Without queries, six of
  our seven judges had error rates below 3%. We did not include a condition without either the debate or the document,
  so we cannot determine how much the debate contributed."
- **J15. The GPT-5.6 sentence.** Suggested: "Four judges (the three GPT-5.6 models and Opus 5.5) still erred more with
  six queries than with none (Table 8). These per-judge differences are descriptive and were not tested; a change in
  the judges between the two collection periods (Section 3.4) could produce such a pattern, as could an effect of
  being offered queries."
- **J16. Discussion limits.** No "stricter query gate" was run. The one-query rise was resolved (corrected p =
  0.0002): low error limits room to improve, which is not a power problem. "isolating the effect of additional
  verification" contradicts Section 3.5 (the offer of a budget, not verification alone).
- **J17. "AI box" and "maximally efficient".** The oracle reads a fixed document, so neither design opens a channel to
  the outside, and debaters steer what gets checked through their wording (the honest debater was told to point out
  claims worth verifying). Cut it or reduce it to "the judge is the trusted party". The best check is the one with the
  highest expected value for the decision, and the word-overlap measure in Table 9 cannot show inefficient choice.
- **J18. Closing recommendation.** Suggested: "These results are consistent with, though they do not test, the
  theoretical case for letting the protocol rather than the judge fix what is verified; a natural next experiment
  would compare the two."
- **J19. Training.** The study already had a prompted adversary (told the judge has limited verification capacity) and
  worlds whose authors were told to include true but irrelevant material, so present learned exploitation as untested.
- **J20.** "We have already mentioned reasons": the codebase reason was not mentioned, and the rest repeats Section 1;
  cut to one sentence. Add one clause on the registered document comparison.
- **J21. Copy.** "witholding", "irrelvant"; the spaced "--" pair (parentheses read better); "judgements" and mixed
  US/UK spelling; "accuracy", "performance" and "baseline" against our "error" and "no-query level";
  "irreducible facts" becomes "facts found only in the document"; numbers from the macros.

## C. Title, abstract and limitations

- **C1. Title.** Agreed by all four: "did not improve" cannot stand as an unqualified declarative (at six, pooled
  error was 0.05 points lower, interval 0.37 lower to 0.30 higher; the second council removed the same wording from a
  heading); no gate wording; "average" or "pooled" if declarative; no causal verb or noun ("improve", "raise", "cost",
  "gain from"); a result-led title states both legs of the registered peak. The choice is D1.
- **C2. Abstract (the co-author writes it).** Must say, budget contrasts first and the judge split right after:
  1. The design in one sentence: preregistered; seven language-model judges; 1,068 questions about invented worlds
     whose documents the judge cannot see; an honest Sonnet 5.5 debater against a dishonest Fable 5.1 debater, each
     debate written once and reused; the judge may check 0, 1, 2 or 6 claims of its choosing with an oracle that reads
     the document, after a gate screens each claim against a rule barring direct requests for the answer; two
     conditions give the judge the document. The prediction came from the authors' pilot.
  2. Pooled error 4.34% with no queries, 5.11% with one, 4.55% with two, 4.29% with six; one query 0.77 points above
     none (95% interval 0.43 to 1.10) and 0.82 above six (0.49 to 1.16); a peak at two not established; six close to
     none on average (0.05 points lower, 0.37 lower to 0.30 higher). The rise is below the 1.5 points registered as
     the smallest of practical interest, though about 18% more errors.
  3. Six of seven judges erred more with one query than with none; the fall from one to six came mostly from Haiku 4.5
     and Qwen3.8; four of seven ended above their no-query level at six. Haiku's 70% is a share of pooled no-query
     error.
  4. With the debate and the document, error was 2.41%, against 4.29% with six queries; part of that is built in by
     how questions were validated, and the comparison crosses the collection split.
  5. About one admitted query in ten was flagged as breaking or possibly breaking the gate rule, and all four findings
     tested by the registered worst-case check (the one-query peak, the exclusion of a 1.5-point peak at one and at two
     queries, the document's advantage over six queries) fail it; comparisons with the no-query conditions cross a
     one-day collection split.
  6. The mechanism, if at all, only as an exploratory reading of judges' explanations of harmful flips.

  Must not: call the result surprising; say verification harms or cannot help oversight in general or for human
  judges; say six matched none or that no budget lowered error; say every judge returned to its no-query level; say
  debate itself performs well; use causal wording ("raised", "reduced") across the collection split; present the
  mechanism as established; or say protocol-directed verification is better. Check the compiled page count after
  adding the abstract, rewriting Section 4.4 and merging the limitations.
- **C3. One limitations paragraph ending Section 5** (replacing the Discussion's limitations paragraph and Section 6):
  "Limitations. Without queries, six of the seven judges had error rates below 3%, which left verification little
  room to help them, and Haiku 4.5 supplies about 70% of pooled no-query error; a harder benchmark with the same
  properties (knowledge asymmetry, multi-step reasoning, plausible wrong answers, facts found only in the document)
  would give a sharper test. We used one debater pairing, and each debate was written once, under a warning that claims
  might be checked, and reused at every budget, so we measured neither any deterrent effect of the warning nor how
  debaters would adapt to a budget, and the results say little about debaters trained against such a judge. By the
  registered worst-case check, the four query findings it tested are not robust to the flagged queries the gate
  admitted (Section 4.4), and the conditions without queries were collected about a day before most query sessions
  (Section 3.4). Models supplied the benchmark, answer keys, oracle answers, audits and labels, with no human labels,
  and several played more than one part (Claude Fable 5.1 wrote half the worlds and was the dishonest debater; Claude
  Opus 5.5 was a judge, the oracle, the gate auditor and the labeller of explanations), so shared errors among related
  models cannot be separated from the effects we report. Appendix I gives the full list." Then close the section with a short paragraph holding the J15 sentence and the
  J18 recommendation. (Both changes are Neon's catch-up amendment: "flagged" matches 4.4, and the list had put the
  J15 sentence alone after the paragraph.)

## D. Decisions for the two authors

- **D1. Title** (two against two among the four; Neon prefers (a); all five accept all three):
  (a) "Does limited judge-directed verification help AI debate judges?" (Fable, Opus, Neon). Makes no claim, so it is the
  weaker unhedged framing T1 asks for.
  (b) "AI debate judges made more errors on average with one fact check offered than with none or six" (Astra; Sol's
  variant: "Higher average judge error with one fact check offered than with zero or six in AI debate"). States the
  registered result. If chosen, the abstract's first results sentence says that Haiku 4.5 and Qwen3.8 supply 0.79 of
  the 0.82-point fall and that four of seven judges ended above their no-query level at six.
  (c) "Average judge error in AI debate was not detectably lower with limited judge-directed verification".
- **D2. Methods opening** (two against two among the four; Neon prefers (a); both acceptable to all five):
  (a) "We test whether letting a judge check a few facts helps or hurts when it cannot see the evidence and must choose
  between the answers of an honest and a dishonest debater (Figure 1)." (Fable, Opus, Neon)
  (b) "Does offering a few fact checks change judge error in debates about a document the judge cannot see? One
  debater defended the correct answer and the other knowingly defended a wrong answer. Figure 1 shows the setup."
  (Astra, Sol)
- **D3. R9 flag sentence** (two against two among the four; Neon prefers (a); both acceptable to all five):
  (a) "Validators also flagged questions where another reading of the document could reverse the answer. A flag did
  not exclude a question, because the check flags many interpretive questions and filtering on it would have favoured
  lookup questions; 262 of the 1,068 analysed questions drew one in at least two of the four responses (Section 4.6)."
  (Fable, Opus, Neon; answers the co-author's "not merely trivia" point, and the reason is in the design record.)
  (b) Keep the existing flag sentence. (Astra, Sol)
- **D4.** Figure 3 placement: Fable and Opus see no need to move it now that 4.1 states the six-of-seven result; Astra
  and Neon would put it beside Figure 2 if space allows (Neon: keeping it in 4.3 is acceptable).
- **D5.** The pilot: cite it in Sections 1 and 2 as the source of the prediction, and say once that the registered
  0.77 points is far below the pilot's headline 7.2 (a 70B judge, one and two queries averaged; about half traced to
  harness bugs), and that the phases are not like-for-like (Appendix H).
- **D6.** Check each 2026 reference against its full text before circulation (Sol read the Elasky and Brown-Cohen full
  texts and the Jhaveri and Hu abstracts).
- **D7.** Cite the Bayesian-network preprint only if it is public by submission.

## E. Neon's catch-up points (not reviewed by the other four)

- **J4.** Name both recurring patterns from Section 4.5, not only the true-fact route: in the other, a loosely worded
  check of the honest debater's point draws a literal NO or NOT ADDRESSED and the judge takes it as a refutation (NO
  alone nets +26 of the +115 net harmful flips; Appendix E's harmful-flip table). The two routes point to different
  remedies: adversarial distraction against oracle interface design.
- **4.2 and 4.3.** Swap them, so the per-judge results follow the pooled test (an author decision; see D4).
- **J14.** Give Haiku 4.5's 21.21% beside the six judges under 3%.
