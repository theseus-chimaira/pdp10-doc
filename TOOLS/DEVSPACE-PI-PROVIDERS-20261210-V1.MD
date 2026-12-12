# DevSpace native Pi provider qualification V1

2026-12-10, Pi 0.80.10 on Linux x86_64. The operator configures
provider authentication using Pi's interactive `/login` command.
Pi manages its own restricted credential store. Agent orchestration
uses the native configured provider interface without retrieving or
handling API keys; remote build workers receive no provider credentials.

The operator confirmed the three accounts/projects have no paid billing
or purchased credits. Native model discovery reported these exact IDs:

| Model | Synthetic inference |
| --- | --- |
| groq/openai/gpt-oss-120b | PASS |
| openrouter/openrouter/free | PASS |
| google/gemini-3.5-flash | PASS |

Qualification used an empty private working directory, a constant test
prompt, an exact response marker and Pi options `--offline --no-tools
--no-context-files --no-extensions --no-skills --no-prompt-templates
--no-session --model MODEL --print`. Offline mode suppresses startup
network operations; inference still uses the selected provider. Each
provider successfully returned the marker. No project source was sent.
The model catalog alone does not establish inference availability.

The corresponding repository-local DevSpace profiles are recognized by
`devspace agents targets`. The test establishes native Pi inference and
profile discovery, not full DevSpace subagent execution with repository
context or distributed emulator execution. Project data disclosure needs
separate scope approval. The zero-cost policy prohibits paid fallback,
and quota exhaustion is a stop condition. Account billing status must
remain free-only; the test does not independently audit billing settings.
