# HEP-Ex-Bench submissions

Each folder under `submissions/` is one evaluated run:

- `claim.toml`, written by the submitter: who ran what, and the commit and tree hash of the pipeline. The pipeline
  itself stays in the submitter's private repository; the hashes are the public record that it existed in that form
  on that day.
- `result.json`, written by the maintainers after evaluation: the row the leaderboard shows.

The pull request that added the claim is the credit log. To submit, see [SUBMITTING.md](SUBMITTING.md); by
submitting you accept [TERMS.md](TERMS.md).

## claim.toml

```toml
schema = 1
task = "HiggsLepMass"            # a task on the board
submitter = "your-github-login"  # must be the author of the pull request
principal = "Some Lab"           # who the row is credited to
config = "P1"                    # guidance level or named configuration
model = "Some Model 2"
harness = "Some Agent"
effort = "high"
human_involvement = "none"       # none | setup_only | iterative
run_index = 1                    # which of your runs of this cell this is, 1..99
attempts_started = 1             # how many runs of this cell you started in total, 1..999

[content]
repo = "your-login/hep-ex-bench-submission-0123456789ab"   # private, used for nothing else; may have history
ref = "main"
commit = "<40 hex>"
path = "0123456789ab"            # folder of this pipeline in that commit; may be left out if it is the whole repo
tree = "<40 hex>"                # git tree hash of that folder (git rev-parse <commit>:<path>)

[terms]
version = "v0"

[reported]                       # optional: the development session, as your harness logged it
tokens_input = 39158289
tokens_output = 309791
tokens_cache_read = 0
tokens_cache_write = 0
dev_wall_s = 24468
pricing_model = "z-ai/glm-5"     # the model's name in the OpenRouter price list
```

Text fields take letters, digits, spaces and `_ . , : + @ ( ) / -` only, up to 80 characters. A pull request may add up to 24 claims (a
batch) if they all point to the same repository and commit, each to its own folder. It may not touch anything else.

## result.json

`status` (`scored`, `no result`, `rule violation`), `pct` (the aggregate score in % of the expert reference, after
all scoring steps), `worlds`, your `reported` numbers, `provenance` (`maintainer-run`), the date, and the hashes from the claim. Nothing
about the evaluation worlds beyond these aggregates is published.

## Reported numbers and cost

Token counts and development time are what the submitter's harness logged; the board shows them as reported. Cost is
never taken from a submitter: the board computes it from the token counts at OpenRouter list prices, the same way for
every row.

## Scores are not frozen

When a task or the scoring rule changes, stored runs are scored again and `result.json` is replaced by a maintainer
commit; the file's history is the record.
