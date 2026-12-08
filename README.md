# levanter gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [Levanter: unit tests download the GPT-2 tokenizer from the Hugging Face Hub](controls/levanter-tests-download-tokenizer-from-hub/)

Levanter is a JAX framework for training language models. Five of its unit tests loaded the GPT-2 tokenizer by name, which downloads it from the Hugging Face Hub when the cache is empty. On a fresh CI runner, offline, or under Hub rate limits, those tests failed in set-up with a network error instead of testing what they were written for, although a copy of the tokenizer was already checked in. PR 1055 uses the local copy. **Resiliency, other I/O, test reliability.** Control case (fixed upstream); captured, not reproduced.

[![What goes wrong](controls/levanter-tests-download-tokenizer-from-hub/diagrams/issue-flow.svg)](controls/levanter-tests-download-tokenizer-from-hub/)

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix. It is a Python test suite, so it could be recorded with appmap-python to show the outbound HTTPS calls.

Details: [controls/levanter-tests-download-tokenizer-from-hub/](controls/levanter-tests-download-tokenizer-from-hub/).
<!-- cover:end -->

AppMap gold trace review cases for levanter: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/levanter-tests-download-tokenizer-from-hub`](controls/levanter-tests-download-tokenizer-from-hub) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
