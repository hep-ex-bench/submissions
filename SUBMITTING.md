# Submitting a run

Written so that a person or a coding agent can follow it with `git`, `gh` (logged in) and Python 3.11+.

## What you need

- A pipeline folder that follows the task's submission contract (`run.sh <dataset> <out>` and what the contract of
  your task lists). Regular files only: no symlinks, no submodules, no Git LFS, no hidden files other than
  `.gitignore` and `.gitattributes`; at most 2000 files, 5 MiB each, 50 MiB together.
- A `NOTICE` file with the no-training notice and the submissions canary in each pipeline folder (see SUBMISSION_POLICY.md).
  `hench submit` adds it for you; with `--existing` you commit it yourself (the command prints the text). A
  pipeline without it can be sent with `--no-canary`; the maintainers then decide whether to take it.

## One command

The first run prints the submission policy and stops. When the person you submit for agrees to it, run it again
with the `--accept-policy <digest>` it printed.

```sh
tools/hench submit path/to/pipeline --claims hep-ex-bench/submissions \
    --task HiggsLepMass --guidance P1 --bundle v0.2 \
    --model some-model-2.1 --harness "Some Agent" --harness-version 1.4.2 --context-window 200k --effort high
```

A run that is not the standard setup (your own prompts, tools, several agents, human steering) adds
`--setup custom --custom-name "..." --custom-version "..." --custom-changes prompt,tools --custom-description "..."`
(optional: `--custom-url`, `--custom-models a,b`, and `--usage model,input,output,cache_read,cache_write` per model); `README.md` says what
counts as standard.

Several runs at once (for example one model on every task) go in one pull request:

```sh
tools/hench submit --batch batch.toml --claims hep-ex-bench/submissions
```

```toml
# batch.toml
[defaults]
guidance = "P1"
bundle = "v0.2"
model = "some-model-2.1"
harness = "Some Agent"
harness_version = "1.4.2"
context_window = "200k"
effort = "high"

[[entry]]
pipeline = "runs/HiggsLepMass"   # relative to this file
task = "HiggsLepMass"

[[entry]]
pipeline = "runs/LepCalib"
task = "LepCalib"
```

If the pipeline already lives in a private GitHub repository of yours, with whatever history the development left
(for example the commits an agent made as it worked), submit that repository as it is:

```sh
tools/hench submit path/to/checkout --existing --claims hep-ex-bench/submissions --task HiggsLepMass ...
```

The checkout's HEAD, clean and pushed, is the claimed commit. Only the files of that commit are taken; the history
is neither required nor evaluated.

One repository is enough for all your runs. A pipeline is the repository itself or one of its top-level folders, so
keep one folder per run and submit them together (`--batch batch.toml --existing`, entries pointing at the folders:
one pull request, one key) or over time (a later pull request claims a later commit of the same repository). The
key reads the whole repository, history included, so it should hold nothing but submissions.

## What the command does, so you can check it or do it by hand

1. Copies the pipeline(s) into a NEW private repository of yours (`hep-ex-bench-submission-<id>`), one folder per
   pipeline. With `--existing` it uses your repository instead. Never point a claim at a repository that holds
   anything else: the key below reads the whole repository.
2. Forks this repository, adds `submissions/<id>/submission.toml` per pipeline, opens one pull request.
3. Waits for a comment by `github-actions[bot]` carrying an SSH public key, checks its fingerprint, and adds it to
   the private repository as a READ-ONLY deploy key (`gh repo deploy-key add`). Accept a key from no one else.
4. Waits for the `Received` comment and removes the deploy key. From then on you may delete the private repository.

If the bot answers "A maintainer will issue the key", nothing is wrong: first-time submitters, large batches and
many open pull requests wait for a person. `/rekey` in a comment asks for a fresh key (at most 5).

After evaluation the pull request is merged and a comment reports your rows; `result.json` appears next to each
claim. Do not push to the pull request after `Received`: a changed pull request has to be taken in again.

## Rules that get a pull request refused

- It changes anything but new `submissions/<id>/submission.toml` files.
- `submitter` is not the account that opened it.
- The tree hash does not match, or the tree holds anything but regular files.
