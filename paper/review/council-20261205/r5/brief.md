# Council round 5: three one-phrase fixes

You are a member of a four-member review council (Members A, C, D and E). In round 4, two members confirmed every
changed entry and signed; Member D and Member A each objected to one or two entries and gave the fix. The clerk applied
those fixes, verbatim or nearly so. Confirm or object to the three fixed texts only. Do not raise new points.

You may check against the repository, read-only, relative to the worktree root (commit b913b6e):
paper/generated/tab_gate_audit.tex (Table 12), paper/sections/appendix.tex (Appendix D), paper/data/*.json, and
../selvarath-debate-llama-recovery/README.md and reports/2026-07-06-preliminary-findings.md (the pilot correction).
Do not edit anything or run scripts.

## J2 (advice to Author B)

Round-4 objection (Member D): the record says two bugs corrupted the pilot's oracle channel, not one: NOT ADDRESSED
replies reached judges as NO, and almost every query was sent garbled (doubled questions); the mechanism split was
retracted because of both.

Fixed text: "Cite the pilot as the source of the prediction and of the hypothesis, never as evidence for the
mechanism. Appendix H does not describe the mechanism; the project's records withdrew the pilot's mechanism shares
because two bugs corrupted its oracle channel (NOT ADDRESSED replies reached judges as NO, and almost every query was
sent garbled); and the Introduction's 'true but irrelevant ... over-weighted' restates a pilot-era hypothesis, not what
Section 4.5 reports."

## II1 (Section 4.4), one sentence

Round-4 objection (Member A): distinguish the observed 1.8 to 5.0% from the upper bounds used for the narrower
robustness reading; that category also includes unclassified flags.

Old: "At the audit's upper bounds, all four findings are therefore not robust to the flagged queries this gate
admitted, even counting only the 1.8 to 5.0% of sessions with a flag that could reveal the answer (Appendix D)."

Fixed: "At the audit's upper bounds, all four findings are therefore not robust to the flagged queries this gate
admitted, even counting only sessions with an answer-revealing or unclassified flag (observed in 1.8 to 5.0% of
sessions, with upper bounds of 3.7 to 7.7%; Table 12)."

(Table 12, paper/generated/tab_gate_audit.tex: budget 1, 1.8 with upper bound 3.7; budget 6, 5.0 with upper bound
7.7.)

## III2 (abstract advice), one added sentence

Round-4 objection (Member A): the round-3 instruction to check the compiled page count was left out.

Added at the end of III2: "Check the compiled page count after adding the abstract, rewriting Section 4.4 and merging
the limitations."

# Your task

Three lines, `J2 | CONFIRM` or `J2 | OBJECT: <concrete reason>`, and the same for II1 and III2. Then `SIGN: yes` if,
with these three texts, you sign the whole list (as in round 4), or `SIGN: no` with the entry that blocks you.
Effort: high. No em-dashes.
