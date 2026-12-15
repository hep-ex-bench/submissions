# HEP-Ex-Bench submissions

Each folder under `submissions/` is one evaluated run:

- `submission.toml`, written by the submitter: who ran what, and the commit and tree hash of the pipeline. The pipeline
  itself stays in the submitter's private repository; the hashes are the public record that it existed in that form
  on that day.
- `result.json`, written by the maintainers after evaluation: the row the leaderboard shows.

The pull request that added the file is the credit log. To submit, see [SUBMITTING.md](SUBMITTING.md); by
submitting you agree to the [submission policy](SUBMISSION_POLICY.md).

## submission.toml

```toml
schema = 1                       # the format of this file; leave as it is
task = "HiggsLepMass"            # a task on the board
submitter = "your-github-login"  # must be the author of the pull request
principal = "Some Lab"           # the name shown on the board; leave out to show your GitHub login

[run]
setup = "standard"               # standard | custom (see below)
guidance = "P1"                  # the prompt tier the agent was given: P0, P1 or P2, as the task numbers them
bundle = "v0.2"                  # the dataset release the participant bundle was built from
human_involvement = "none"       # none | setup_only | approval (a person only let it continue) | iterative
index = 1                        # which of your runs of this cell this is, 1..99
attempts_started = 1             # how many runs of this cell you started in total, 1..999

[agent]
model = "some-model-2.1"         # the exact model id with its version, as the provider names it
harness = "Some Agent"           # the agent program that ran the model
harness_version = "1.4.2"
context_window = "200k"          # the context window setting, e.g. 200k, 1M; "varied" if a custom system's agents differ
effort = "high"                  # the reasoning or effort setting; "varied" likewise

[custom]                         # only with setup = "custom"
name = "Lab Analysis System"     # what the row is called
version = "v1.2"                 # the release or commit of the system that ran
url = "https://github.com/some-lab/system"   # optional: its repository or paper
models = ["some-model-2.1-mini"] # optional: models it runs beside [agent].model, which is the main one
changes = ["prompt", "tools", "multi_agent", "models", "knowledge"]
description = "orchestrator with executor and reviewer subagents; literature retrieval"

[content]
repo = "your-login/hep-ex-bench-submission-0123456789ab"   # private, used for nothing else; may have history
ref = "main"
commit = "<40 hex>"
path = "0123456789ab"            # folder of this pipeline in that commit; may be left out if it is the whole repo
tree = "<40 hex>"                # git tree hash of that folder (git rev-parse <commit>:<path>)

[policy]
version = "v0"

[reported]                       # optional: the development session, as your harness logged it
tokens_input = 39158289
tokens_output = 309791
tokens_cache_read = 0
tokens_cache_write = 0
dev_wall_s = 24468
pricing_model = "z-ai/glm-5"     # the model's name in the OpenRouter price list

# a system that runs several models reports the tokens per model instead:
# [[reported.usage]]
# pricing_model = "some/model-2.1"
# tokens_input = 1000000
# tokens_output = 20000
```

**Standard or custom.** A run is `standard` when the agent got the participant bundle as `hench pack` builds it, one
of its prompt tiers unchanged, one session within the task's time limit, and no human input after the start; only the
model or the agent program differs from the runs already on the board. Anything else is `custom`: name the system,
list what differs and describe it in a sentence or two (up to 300 characters). The changes are: `prompt` (own
instructions or methodology around the task's prompt), `tools` (tools beyond the agent program's own), `multi_agent`
(several agents or sessions), `models` (more than one model), `knowledge` (retrieval of literature or other outside
material), `data` (data beyond the bundle), `budget` (more time than the task's limit), `human` (a person approved or
steered). Custom runs are scored the same way and shown apart from the
standard ones.

Text fields take letters, digits, spaces and `_ . , : + @ ( ) / -` only, up to 80 characters. A pull request may add up to 24 submission files (a
batch) if they all point to the same repository and commit, each to its own folder. It may not touch anything else.

## result.json

`status` (`scored`, `no result`, `rule violation`), `pct` (the aggregate score in % of the expert reference, after
all scoring steps), `worlds`, your `reported` numbers, `provenance` (`maintainer-run`), the date, and the hashes from the submission file. Nothing
about the evaluation worlds beyond these aggregates is published.

## Reported numbers and cost

Token counts and development time are what the submitter's harness logged; the board shows them as reported. Cost is
never taken from a submitter: the board computes it from the token counts at OpenRouter list prices, the same way for
every row.

## Scores are not frozen

When a task or the scoring rule changes, stored runs are scored again and `result.json` is replaced by a maintainer
commit; the file's history is the record.

## License

The tools, the workflow and the documents of this repository are under Apache-2.0 (`LICENSE`).  Submitted pipelines are
not stored here; `SUBMISSION_POLICY.md` governs them.
