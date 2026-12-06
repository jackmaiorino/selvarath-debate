# Council synthesis: the co-author's review and new sections (third council)

Run 2026-12-05, `council-runs/20261205-1100-joey-review`. Artifact: commit b913b6e on the co-author's `main`: the
co-author's new Introduction, Background and Discussion, a new title, a red note on the gate framing (T1), and markup
of our Methods section (red comments R1 to R22: needs a change; blue spans B1 to B7: sounds like an LLM). Seats named
by the author: Astra, Sol, Fable, Opus and Neon. Access mode `files` (Neon pasted text only). The clerk wrote the
briefs, ran the rounds, merged wordings where marked, and did not vote. The outcome is `final-change-list.md`.
Member labels in rounds 2 to 5: A Sol, B Neon, C Fable, D Opus, E Astra (`roster.json`).

## Roster

| Seat | Model that served | Effort | Tool use | R1 | R2 | R3 | R4 | R5 |
|---|---|---|---|---|---|---|---|---|
| Astra | gpt-6.2-astra (log header) | xhigh R1-R2, high after | 16, 23, 21, 13 read-only commands; web sources cited from R2 | revise 96 | revise 97 | revise 96 | sign | sign |
| Sol | gpt-6.2-sol (log header) | xhigh R1-R2, high after | 9, 0, 11, 16 commands; web sources cited from R2 | revise 95 | revise 96 | revise 96 | no (II1, III2) | sign |
| Fable | claude-fable-5-2 (transcript) | xhigh stated in brief | file reads; 3 WebFetch in R1 | revise 82 | revise 85 | approve 82 | sign | sign |
| Opus | claude-opus-5-5 (transcript) | xhigh stated in brief | file reads; 6 WebFetch in R2 | revise 80 | revise 92 | approve 72 | no (J2) | sign |
| Neon | Gemini 4 Neon (High) / gemini-4-neon (meta file) | High | none (pasted text) | revise 92 | absent | absent | absent | absent; catch-up: sign 93 |

Neon sat round 1 only: its round-1 call left Antigravity's weekly Gemini quota at 0% (reset 2026-12-09 04:41 UTC). Its
round-1 position was cross-examined, anonymised, in round 2; findings of its that were refuted had no defender.

Catch-up (same day, once Antigravity showed the Gemini quota back at 100%): Neon received the final list, its own
round-1 reply and the round-1 material (`r6-neon/brief.md`) and signed, confidence 93. One amendment, applied: C3
says "flagged" for "rule-breaking" queries, matching 4.4, and closes Section 5 with the J15 sentence and the J18
recommendation. It preferred (a) on D1, D2 and D3 with every other option acceptable, so each tie is now three
against two (Fable, Opus and Neon against Astra and Sol: two families against one), and it would put Figure 3
beside Figure 2 if space allows. Three points of its own (J4's second pattern, swapping 4.2 and 4.3, Haiku's rate
in J14) are in the final list's Part E, not reviewed by the other four. A first call was cut off by Antigravity
after about 191 KB of a 227 KB brief, before the list and the task; Neon answered it as a juror on the debate
track instead: D1, the question title first and Member E's result-led title as the declarative alternative; D2,
replace all of 4.4, with a text that matches the final 4.4 in substance (`r6-neon/neon-call1-truncated.md`). Astra
and Sol share a family, as do Fable and Opus, so agreement within a pair counts for less than agreement across pairs.
The R2 to R5 "revise" verdicts of Astra and Sol were about wording errors in the clerk's consolidated text, each with
its fix; no seat objected to a decision.

## Outcome

All four active seats signed the final list in round 5. On the co-author's 31 marks (T1, R1 to R22, B1 to B7, and our
own old note L1 in Section 6), the final dispositions are: act on it fully 14 (R1, R3, R6, R13, R21, R22, all seven
blue spans, L1); act in part 15 (T1, R2, R4, R5, R7, R9, R10, R11, R12, R14, R15, R16, R18, R19, R20); move to the
supplement 1 (R17); keep 1 (R8, which was praise). Three wordings split two seats against two with every option
acceptable to all four: the title, the Methods opening and the R9 flag sentence (final list, Part D).

Where the co-author was right: the opening reads as if the judge knew the dishonest debater was stronger (R1); answers
differ, they are not opposites (R3); the Methods carried too much procedure and too many integrity assurances (R2,
R10, R11, R17, R20, B2, B5, B6); three phrases were opaque (R13, R21, R22); and every blue span had a concrete
machine-writing tell (staged openers, stacked absolute assurances, "exactly", "registered" as a credential).

Where the council disagreed with the comment as written: "irrelevant" is wrong for R12 (the registered panel
changed), R15 (readers need the oracle's reliability), R16 (the time split is the only alternative explanation for
every comparison with no queries, though the paragraph never said so) and R19 (Section 4.1 relies on the threshold);
each was shortened instead of cut. R5's "round to 1300" would be wrong (1,370 is the exact median). R9's "genuinely
defensible" contradicts the authoring prompt. R18: the pooled test is the registered primary analysis and stays;
the per-judge picture moves up beside it. T1: the gate leaves the title, but "did not improve" is itself a query
result exposed to the gate, so the caveat stays in the text, shortened.

On the co-author's own sections, all five seats in round 1 found the same main problems (final list, Parts B and C):
the title asserts an absence at six queries that the data do not establish; "Surprisingly" when the inverted U was
the preregistered prediction from the authors' own pilot; the decision-theory sentence needs its conditions; the
mechanism sentence presents an exploratory, post hoc reading as a finding; "debate performs well", "the stricter query
gate" and the GPT-5.6 sentence do not match the results; the AI-box argument and the closing recommendation go beyond
the design; and several descriptions of cited work need correcting.

## Debated disputes

One track (same defender, same challengers), three turns; the challengers' last word was the round-3 sign-off. No
jury: all four active seats were parties.

| # | Dispute | Defender, challengers | How it ended | Decisive argument |
|---|---|---|---|---|
| D1 | May the title say "did not improve"? | Fable; Opus, Astra, Sol | Narrowed (turn 1, then turn 3). Fable withdrew "did not improve" as an unqualified declarative and accepted Opus's rule against causal nouns and the rule that a result-led title states both legs of the peak. Left: a preference split, question title (Fable, Opus) against result-led (Astra, Sol), all four calling both accurate. | The sign at six (pooled error 0.05 points lower, interval 0.37 lower to 0.30 higher) with the second council's S6 precedent; then, against cutting "or six", that the one-against-six leg is the only leg collected within one period. |
| D2 | The text of Section 4.4 | Fable; Opus, Astra, Sol | Narrowed. All accepted replacing the whole section; Fable's turn-3 text, amended in rounds 3 to 5, is final. | Opus's sourced point that the check "gives no verdict" on six against none (amendment 3 computed its bound), not that it is "silent"; Astra and Sol's points that the label attaches to the four tested findings and that they fail even under the narrow flag category. |

## Withdrawn and corrected along the way

- Round 2: Opus withdrew "no budget lowered pooled error" (it contradicts 4.29% against 4.34%) and its claim that the
  re-hosted gate screened less strictly; Fable withdrew Blackwell 1953 for Good 1967 and its "costly" citation;
  Astra withdrew "the reasons followed the verdict" (the format requested that order; compliance was not measured).
- Rounds 3 to 5 corrected the clerk's consolidated text: "screens out requests for the answer" promised a success the
  audit did not show; "fewer than 3% of questions" used the wrong denominator; "as preregistered" misattributed the
  gate check to the original plan; "sees only the debate" was wrong for query conditions; "screened every main-run
  query" overstated the deployment's role; the robustness label must attach to the four tested findings; the pilot's
  oracle channel had two bugs, not one; and the narrow flag rates needed their upper bounds.

## Missed by all (raised in round 2 and folded into the list)

Numbers in the co-author's sections should come from the macros (Fable). One vocabulary for the main text (Fable).
The authoring prompt told world authors to include true but irrelevant material and allowed wrong answers to cite
true facts, which bears on the proposed mechanism and on the Discussion's training worry (Opus, Astra). The pilot post
already described the mechanism the Introduction presents as a finding (Opus, Astra, Sol). Appendix H's pilot point is
a 70B comparison only (Sol). The document-only condition is untouched by the debaters' warning (Astra).

## Deviations from the council procedure

- Seats were the five the author named; Carbon did not sit.
- Fable and Opus ran round 1 at 15:05, four hours after the others: the Claude account they run on was at 99% of its
  weekly limit until a 15:00 reset, and the author's own account was past its 85% stop line.
- Two disputes were argued in one track and the fourth turn was folded into round 3; there was no jury.
- Rounds 3 to 5 (sign-off, confirmation of changed entries, confirmation of three fixes) were added because the author
  asked for convergence.
- Codex effort was high, not xhigh, from the debate on (Codex was at about 75% of its weekly allowance).
- Seats checked cited papers and the pilot post on the web; the files mode does not forbid it.
- The clerk merged members' wordings in the consolidated list, marked as such; each merge was then accepted or amended
  by the seats.
