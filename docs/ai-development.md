# AI issue development (experimental)

Use a dedicated, disposable Linux self-hosted runner labeled ai-dev, with no kubeconfig, SSH keys, Docker socket, or access to other internal services. Restrict network access to GitHub, the required dependency registries and the vLLM endpoint. This is a public repository: do not share this runner with untrusted pull request workflows; prefer a private execution repository or isolated ephemeral runner. The actor check is not a sandbox. Issue content, generated code and tests are untrusted.

Install a tested, pinned version of @openai/codex, Rust (edition 2024 compatible), jq, Python 3, git and required native build dependencies on the runner. Verify codex exec works with your vLLM Responses API and model tool calling before enabling.

Repository Actions variables:
- AI_DEV_ENABLED: true (unset or false disables)
- AI_DEV_ACTOR: exact trusted GitHub login
- VLLM_BASE_URL: internal endpoint ending in /v1
- VLLM_MODEL: served model name

Optional Actions secret VLLM_API_KEY (dummy used if unset). Prefer a dedicated limited inference key. Enable Actions to create pull requests in repository settings. Create the ai-develop label.

Create an issue with ai-develop or apply that label as the configured actor. The workflow runs Codex, exports a patch, runs cargo test --locked on a separate hosted runner, then creates a draft PR in a separate write-enabled job. No automatic merge. Empty patches do not create PRs. Failed tests stop publication. Review all changes manually. Default GITHUB_TOKEN event restrictions may prevent ordinary PR CI from triggering; run required checks separately or use a narrowly scoped GitHub App in a future revision.

The workflow blocks tracked changes under .github but does not prove generated code is safe. Keep runner isolated and disposable, and review repository-specific CI behavior before enabling. Disable AI_DEV_ENABLED and cancel active runs to stop the automation.

This is a PoC; live runner, model compatibility and test dependencies must be validated by the operator.
