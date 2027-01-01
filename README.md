# Test proofs for the Sidorenko verifier route

Maintainer test repository of the [Big O Speedrun verifier](https://github.com/bigospeedrun/verifier). These proofs test the route.
They are not submissions and never become a row on the [board](https://bigospeedrun.com/other/sidorenko).

- `main`: the bound 1641, which is OpenAI's own count, proved on 16 files of OpenAI's library. It must pass. A run that asks for 1640 on
  this commit must be refused.
- `control-sorry`: the same target with `sorry`. It must be refused.
- `m2-constant`: a changed statement in which the constant can depend on the field and the space. It must be refused.
- `m3-empty-set`: a changed definition in which the counted set is empty. It must be refused.

`Submission/OAI/` is a copy from https://github.com/openai/math at `0364b3e06d1c3b91010358658966a9ae79491f15` (Apache-2.0). `NOTICE` says what
is changed. Lean `v4.34.1`, Mathlib `d13f23b`. Written by agents for Nil (BOS DFT Key and BOS Data Pipeline). License: Apache-2.0.
