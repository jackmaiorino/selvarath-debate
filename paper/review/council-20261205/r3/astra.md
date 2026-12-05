I1 | ACCEPT  
I2 | PREFER (b) | ACCEPTABLE: (a) | Option (b) names the outcome and makes clear that the judge chooses an answer.  
I3 | ACCEPT  
I4 | AMEND: “Two debaters read a fictional world document and argue for different answers to a question about it. In the four budget conditions, the judge starts with the question, the two answers and the debate.”  
I5 | ACCEPT  
I6 | ACCEPT  
I7 | ACCEPT  
I8 | ACCEPT  
I9 | ACCEPT  
I10 | PREFER (b) | ACCEPTABLE: (a) | The revised wording about plausible wrong answers and the existing flag sentence distinguish what the authors sought from what the validators allowed.  
I11 | ACCEPT  
I12 | AMEND: “We assigned Fable to the dishonest side because we expected it to be stronger. In development, judges made more errors with this pairing than when Fable debated itself (Appendix B).”  
I13 | ACCEPT  
I14 | ACCEPT  
I15 | ACCEPT  
I16 | ACCEPT  
I17 | OBJECT: “Screened every main-run query” overstates the deployment’s role. Mechanical checks could reject a query before it reached the classifier. Replace the first sentence with “After the provider withdrew the gate classifier, a dedicated deployment of the same model and prompt made every main-run classifier decision.” Keep the collection split and its consequence.  
I18 | ACCEPT  
I19 | ACCEPT  
I20 | ACCEPT  
I21 | ACCEPT  
I22 | ACCEPT  
I23 | AMEND: “We compare budgets offered. When offered queries, judges saw their budget, could stop immediately and had extra opportunities to write before deciding. The comparison cannot isolate the effect of a single oracle reply.”  
I24 | PREFER (c) | ACCEPTABLE: (a), (b) | Option (c) credits the pilot and states both comparisons without asking readers to interpret “inverted U.”  

II1 | ACCEPT  
II2 | OBJECT: In (d), the two ordinary 95% intervals excluding zero is not the registered decision rule. In (e), 10% was a development requirement, not a predicted main-run error rate. Use “The registered joint test supports a peak at one query after correction for the two budgets tested (corrected p = 0.0002). It does not compare one query directly with two.” Retain I20 and write “At the observed 4.34% no-query rate, the rise amounts to about 18% more errors. We set the 1.5-point threshold when the design required at least 10% pooled no-query error in development.”  
II3 | AMEND: For (d), use “Without the three Claude judges, error was still higher with one query than with none (0.94 points). The difference between one and six was smaller (0.36 points), and the joint peak test did not pass the correction for two budgets (corrected p = 0.056).”  
II4 | ACCEPT  
II5 | OBJECT: “As preregistered” attributes the gate check to the original plan. Amendment 3 explicitly identifies it as a deviation specified before the run resumed. Keep (a). For (b), use “Under the preregistration and the outcome-blind gate amendment, these checks qualify the interpretation of the primary result (Appendices A and D).”  
II6 | ACCEPT  
II7 | AMEND: “Use query, budget, no-query and error consistently for this experiment. Preserve the terminology of cited work when describing its measures. Use generated macros for frozen numerical results wherever available, and check remaining quantities against their source.”  

III1 | PREFER (b) | ACCEPTABLE: (a), (c) | “AI debate judges made more errors on average with one fact check offered than with none or six” reports both registered comparisons and makes no claim about six versus zero.  
III2 | OBJECT: “Screens out requests” promises success the audit did not establish, and “the query findings are not robust” extends the label beyond the four findings assessed. Use “a gate screened each claim before it reached the oracle” and “About one in ten distinct admitted claims was flagged as violating or possibly violating the rule. All four findings assessed for robustness failed the registered worst-case check. Comparisons with the no-query conditions largely crossed a one-day collection split.”  
III3 | AMEND: Replace the first sentence with “Six of seven judges had no-query error rates below 3%, leaving little room for improvement. Haiku accounted for about 70% of pooled no-query error. A harder benchmark with the same task requirements could give a sharper test.”  

J1 | ACCEPT  
J2 | ACCEPT  
J3 | ACCEPT  
J4 | ACCEPT  
J5 | ACCEPT  
J6 | ACCEPT  
J7 | ACCEPT  
J8 | AMEND: “Condon et al. gave an earlier result for probabilistic verifiers. Brown-Cohen et al. (2026) characterize PSPACE/poly by debate protocols whose verifier adaptively reads O(log n) bits from the input and transcript together. Functions depending on every input bit require Ω(log n) queries. The protocol specifies how the verifier chooses its next bit.” [Brown-Cohen et al., Section 2](https://arxiv.org/html/2602.08630v1#S2)  
J9 | ACCEPT  
J10 | AMEND: “Quotation checking was automatic. Here the judge chooses which claims to submit, subject to a rule intended to prevent requests for the answer.”  
J11 | AMEND: “Kenton et al. found that judges given the article directly scored highest on their extractive tasks. We saw the same ordering descriptively: error was 0.59% with the document alone and 4.34% with debate alone (Table 1, Appendix A). Our selection procedure favoured questions answerable from the document.” [Kenton et al., Section 4.1](https://arxiv.org/html/2407.04622#S4.SS1)  
J12 | OBJECT: “Apart from our own pilot” still excludes the project’s published follow-up comparisons in Appendix H. Use “Our pilot varied the judge’s own oracle budget. Here we test its prediction on new worlds with seven judges and a preregistered comparison across budgets (Appendix H).” [Public pilot](https://www.lesswrong.com/posts/2a3vce7WooJ4XkDqw/limited-verification-can-hurt-debate-oversight) · [Project follow-up reports](https://manifund.com/projects/testing-failure-modes-of-debate-style-ai-control-schemes-tewkbpvy1s)  
J13 | ACCEPT  
J14 | ACCEPT  
J15 | ACCEPT  
J16 | ACCEPT  
J17 | ACCEPT  
J18 | ACCEPT  
J19 | ACCEPT  
J20 | ACCEPT  
J21 | ACCEPT  

V2: Put Figure 3 beside Figure 2 if space permits. Readers can then see immediately how much the seven-judge mean conceals.  
V3: Cite the public pilot where the prediction first appears. If quoting its 7.23-point estimate, identify the 70B judge and the average of the one- and two-query budgets. Appendix H can give the corrected-harness estimate and explain the differences between phases.  
V6: Take the settings trim. Omit “as in our pilot” after the interface explanation. The pilot described a similar-looking failure, but its example involved an oracle returning NO where the document was silent. Section 4.5 describes judges misinterpreting an answer the labellers judged correct. [Pilot, note 4](https://www.lesswrong.com/posts/2a3vce7WooJ4XkDqw/limited-verification-can-hurt-debate-oversight)

MOST IMPORTANT: II1 preserves the distinction between a measured error peak under the deployed gate and the unresolved question of what would happen if every admitted claim obeyed the rule.  
VERDICT: revise  
CONFIDENCE: 96
