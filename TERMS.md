# Submission terms (v0, draft)

Short and in plain language. By opening a submission pull request you agree to these.

1. **You may submit it.** The pipeline is yours to share with us, and the fields of the claim are true to the best
   of your knowledge, including how much a human was involved and how many runs you started. Report every run you
   started for a cell, not only the best one.
2. **What we do with it.** We fetch the one commit you name, keep a private copy for as long as the benchmark runs,
   run it on our evaluation worlds, and publish a leaderboard row with the aggregate score. We do not publish your
   pipeline, pass it to others, or use it to train models.
3. **What becomes public.** Your claim file (names, labels, commit and tree hashes, and the token counts and wall
   time you report), the result row, and the pull request itself. These stay public; there is no planned release of
   the pipeline later.
4. **Reported numbers.** Token counts and development time are yours and are shown as "reported". Any cost on the
   board is computed by us from the token counts at public list prices, the same for everyone; what you actually
   paid is not asked and not shown.
5. **Publishing it yourself.** You may publish your pipeline. We would rather you did not while the task is live,
   because public solutions end up in training data. If you do: tell us, keep the `NOTICE` file with the no-training
   notice and the canary string in it, and accept that your row is marked as public.
6. **No-training notice.** The `NOTICE` file states that the content is benchmark material and must not be used to
   train or tune machine-learning models, and carries the benchmark's canary string. It is a request with whatever
   legal weight the licence of your code gives it, not a technical barrier.
7. **When it is evaluated.** By hand, when the organisers' computing allows. There is no deadline and no promise
   that every submitted run is evaluated; if we take only some of a batch we say which.
8. **Scores can change.** When the tasks or the scoring rule change, stored runs are scored again under the new
   rule and the published row is replaced; the history of the result file shows it. We may also decline or remove a
   submission (a rule violation, a claim that turns out wrong). Ask and we remove your row; the pull request
   history stays.
