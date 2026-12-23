# 03 · Attestation

Attestation is how you check that a model really runs inside a TEE (secure
hardware), instead of taking someone's word for it.

| What | Use it for | Is it proof? |
|---|---|---|
| [`verify_quote.py`](verify_quote.py) | Learning how a check works | **No.** It makes its own mock quote and never contacts NEAR AI |
| [NEAR AI Cloud Verifier](https://github.com/nearai/nearai-cloud-verifier) | Checking a real model | **Yes**, if every check below passes |

**Never use the result of `verify_quote.py` in your app, demo or delivery
report.** If you show users a "runs in a TEE" badge, it must come from the real
check.

## Learn: run the mock

```bash
pip install -r requirements.txt
python verify_quote.py            # all mock checks pass
python verify_quote.py --tamper   # a changed quote is rejected
```

## Check a real model

Use a separate folder and virtual environment, outside your project. Use
Python 3.10 to 3.13: on 3.15, one of the packages (`ckzg`) failed to install.

```bash
git clone https://github.com/nearai/nearai-cloud-verifier.git
cd nearai-cloud-verifier
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python py/model_verifier.py --model z-ai/glm-5.3-flash
```

Use the same model name as `NEARAI_MODEL` in your `.env`.

NEAR AI's README asks for an `API_KEY`, but this command worked without one when
we tried it. If you do need a key, set it as an environment variable and never
commit it. A **wrong** key gives you an empty report, not a clear error.

### Read the result: don't trust the exit code

The tool can finish without an error even when a check fails or there was
nothing to check. Look for a section called **`Model attestations: (#1)`**. In
that section, all of these must say `True`:

```
Intel TDX quote verified: True
Report data binds signing address: True
Report data embeds request nonce: True
GPU payload nonce matches request_nonce: True
NVIDIA attestation verdict: True
mr_config matches compose hash: True
```

- There can be more than one model section (`#2`, `#3`). Check them all.
- **No model section means not verified**, even if the gateway section passes.
  You will see this for third-party models such as `z-ai/glm-5.3`, or if the key
  is wrong.
- A model on AMD hardware prints `SEV-SNP` lines instead of the Intel ones.

### If you show the result in your app

- Show "verified" only when a model section exists and every check passed.
  Anything else, including an error or a timeout, is "not verified".
- Show the model name and the time of the check. A check from last week says
  nothing about today.
- This checks the servers that host the model. It doesn't prove that one
  particular answer came from them. For that, see `py/chat_verifier.py` in the
  same repository.

Tested on 2026-12-23 on macOS with Python 3.13, using verifier commit `fc7c269`.
We haven't tested these steps on Windows. The tool can change, so check its
README if something looks different.
