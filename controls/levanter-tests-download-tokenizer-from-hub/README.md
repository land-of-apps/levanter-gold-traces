# Levanter: unit tests download the GPT-2 tokenizer from the Hugging Face Hub

    upstream       marin-community/levanter
    what it is     JAX training framework for language models. Its test suite exercises
                   data pipelines and SFT (supervised fine tuning) loaders that need a
                   tokenizer
    stack          Python, pytest, transformers
    BASE           14874fd0dc23e3ed29fe04c6254ec27b3d398c1e   parent of the fix
    HEAD           d864d1d27c3f5527760ad91eca901eba56e3a3d5   "Avoid network downloads in tests
                                                              (#1055)", 2025-07-13
    pull request   https://github.com/marin-community/levanter/pull/1055
    taxonomy       AI-H06  test fixture or seed step makes a real external call
    crawl record   files/crawl-record.json (agent: OpenAI_Codex, kind: fixes, confidence: high)
    status         captured, not reproduced

HEAD is the fix. The defect is on BASE. This is the one case in the set where the defect
lives in the tests, not in the shipped code, which is family H's point: a path that is
assumed pure (a unit test) performs an outbound call.

## The defect, read from the code at BASE

Five tests across `tests/test_sft.py` (lines 25, 78, 86), `tests/test_supervised.py`
(line 17) and `tests/test_text.py` (line 69) begin with

```python
tokenizer = AutoTokenizer.from_pretrained("gpt2")
```

`from_pretrained` with a bare model id consults the local Hugging Face cache and, on a
miss, issues HTTPS requests to `huggingface.co` for `tokenizer.json`,
`tokenizer_config.json`, `vocab.json`, `merges.txt` and `config.json`. On a fresh CI
runner the cache is empty, so every test run downloads. Offline, or under Hub rate
limiting, the test fails in setup with a network error rather than in the assertion it
was written for. There is no `conftest.py` at BASE, and `tests/gpt2_tokenizer_config.json`
already exists in the tree but is not used by these tests.

## The fix

A new `tests/conftest.py` adds a session-scoped `local_gpt2_tokenizer` fixture that
copies the checked-in `gpt2_tokenizer_config.json` into a temporary directory as both
`tokenizer.json` and `tokenizer_config.json`, writes a minimal `config.json`, and calls
`from_pretrained` on that directory path. The five tests take the fixture as an argument.
Full diff in `files/fix.diff` (4 files, +35 −13).

## Why nothing names it

Catalogues describe defects in products. A test that reaches the network is a defect in
the evidence for the product, and only tools that observe the test process see it. Static
analysis sees a normal library call. In a recording it is the shape: an `http_client_request`
event to `huggingface.co` whose parent frame is a pytest test function, on BASE, and no
such event on HEAD.

## Reproduction plan (not run)

1. `pip install -e ".[test]"` at BASE (or the project's `uv sync`). The tests in question
   do not need a GPU or a TPU.
2. Probe: run the five tests with an empty `HF_HOME` and `HF_HUB_OFFLINE=1`.
   BASE: five errors during setup, `OSError` or `LocalEntryNotFoundError` from
   `huggingface_hub`.
   HEAD: the same five tests pass offline.
3. Control: run them with network allowed and an empty `HF_HOME`. Both sides pass, and
   BASE shows the download, which separates "the test needs the network" from "the test
   is broken".
4. Record with `appmap-python` around pytest with network allowed. `appmap.yml` records
   `levanter` and `tests`, `transformers` and `huggingface_hub` shallow. The events to
   count are `http_client_request` under each test function. BASE: at least one per test
   on first run. HEAD: zero.

Expected: step 2 fails on BASE and passes on HEAD. Step 4 counts differ.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-H06 crawl record, verbatim
    files/fix.diff            the fix, tests/ only
