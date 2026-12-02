# Report cost and model time as a question posed after the results; H3 stays as registered

Decided by the lead on 2026-12-01, after both runs and with all their results known, while revising
the paper. In both freezes the settlement rule and the confidence rule built identical stores, so H3
(at matched asks, the settlement rule leads to fewer wrong answers than the confidence rule) was not
tested: "rules coincide; H3 not tested at write time" (`confirmatory.result` in
`results/thin/summary.json` and `results/second/summary.json`). The lead decided that the paper's
main message is what happened when the two rules chose the same claims. Their accuracy was the same
up to run-to-run noise, and the settlement rule chose them at under a tenth of the confidence rule's
method cost and model time. A rule's model time is the summed wall time of the model calls it needs
to build its stores, the baseline battery's seconds left out. This is how it is reported:

- **H3 and the headline stay as registered.** The paper states H3 and the headline of ADR 0010 as
  registered, and reports H3 as not tested in both freezes. Neither is reworded to fit the results.
  If the paper uses its own names for the rules, it maps them once to the freeze's rule ids.
- **The main message is a descriptive result.** This comes close to what two ADRs rule out, so the
  line is drawn here. ADR 0006 rejects choosing the headline after results. ADR 0010 keeps the
  headline whatever the results show. The main message was chosen after both runs, with their
  results known. So it is not called the headline or a test of the headline. It is stated next to
  the headline and H3, with their result, and its question about cost and time is labelled as posed
  after the results.
- **Cost and time are descriptive, and the question is labelled post hoc.** Token cost has been
  descriptive since ADR 0006 and the spec's hypothesis roles (#26), fixed before any result. On
  2026-10-22, before the first run, the lead set how cost and time are reported per rule (#53). The
  aim was "to report whether the settlement rule costs more or less than the confidence rule, in
  money and in time", with the seconds "descriptive only, with no test". PR #142 built it into the
  summary before the first run's first call (`descriptive.cost.method`). Neither freeze note
  mentions cost or time per rule. Three things came after both runs: leaving out the battery's
  seconds, which #53 charges to the settlement rule; the shares and multiples; and asking about cost
  and time as a question in the paper. The figures are in the second run's write-up ("Cost", "Model
  time per rule"). The write-up gives each rule's time with and without the battery's seconds, and
  both counts are under a tenth. Whichever count the paper reports, it says whether the seconds of
  the data checks are in.
- **"Same accuracy" only with its cause.** It is stated only as following from identical stores, and
  only for these two runs. The measured accuracies differ by run-to-run noise: over all defect
  probes in the second run, 0.741 for the settlement rule and 0.778 for the confidence rule.
- **No claim that either rule is better.** Here "better" means fewer wrong answers at matched asks,
  which is H3, and H3 was not tested. "Under a tenth" is stated for choosing the claims
  (`descriptive.cost.method`). The second run's write-up also gives the shares with the answers
  counted, and the method cost with fewer samples (#174).

This chooses no new headline. The headline is still ADR 0010's, and its test, H3, is reported as not
tested. This extends ADR 0006, which lists token cost as descriptive, and ADR 0010, and amends
neither.

## Considered Options

- **Rewrite H3 around cost and time.** Rejected: ADR 0006 fixes the hypothesis roles before any
  result and rejects a headline chosen after results as a forking path. Rewriting H3 after its
  results is the same path, and both freezes are public.
- **Report cost and time as a result with no label.** Rejected: a reader could take a comparison
  made after the results for a registered one.
- **Keep cost as a figure with no question about it,** as the paper did before 2026-12-01. Rejected:
  H3 was not tested in either freeze, so the headline has no result of its own, and the comparison
  of cost and time is now the paper's main message. It is asked as a question, labelled post hoc and
  kept apart from H3 and the headline.

## Consequences

- The paper's Introduction keeps H3 as registered, with its result (not tested), and adds cost and
  time as a further question. The question is descriptive and labelled as posed after the results.
- The second run's write-up is the committed source for the model-time figures. Both runs'
  `summary.json` (`descriptive.cost.method`) are the source of the cost figures and of each rule's
  `seconds_total`, which for the settlement rule includes the battery's seconds.
- Nothing under `freeze/`, `predictions/`, `injections/` or the results data changes. ADR 0006 and
  ADR 0010 stay as written.
