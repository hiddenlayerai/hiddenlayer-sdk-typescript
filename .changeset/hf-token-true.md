---
"@hiddenlayerai/hiddenlayer-sdk": patch
---

`scanHuggingFaceModel` sends the Hugging Face token configured on the machine when `hfToken` is `true`

- fixed: `hfToken: true` now sends the token configured on the machine: `HF_TOKEN`, then `HUGGING_FACE_HUB_TOKEN`, then the file `hf auth login` saves (`HF_TOKEN_PATH`, else `$HF_HOME/token`), as `hf_token=True` does in the Python SDK. It used to send no token, so a private or gated repository failed as an anonymous request. A string token, `false` and no value behave as before.
- fixed: with `hfToken: true` and no token configured, the scan now rejects before downloading anything, with an error naming where it looked, instead of scanning anonymously. Leave `hfToken` out to scan a public repository without a token.
