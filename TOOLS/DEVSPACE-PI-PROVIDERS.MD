# DevSpace native Pi provider qualification

## Current status: retired

2026-12-14: operator ended Pi use and external-provider screening.
All remaining Pi profiles are disabled; no direct Pi or browser-model
dispatch. Direct primary-assistant work with DevSpace tools is the
default. Codex is permitted only on explicit request for the current
task and subject to existing included quota, daily session limit,
medium-or-higher reasoning and 1800-second inference deadline.
No automatic delegation. Installed clients and remaining credentials
are unchanged. DAIMOS/AGENTS.md is authoritative.

The qualification records below are historical observations.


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

## Current profile names

Repository-local profiles in DAIMOS/.devspace/agents use names without
development revision suffixes. The seven active profiles are recognized
by devspace agents targets; provider/model/description metadata is
unchanged. The three disabled profiles remain disabled. No inference
or provider authentication was exercised during the rename.


## Cloudflare profile disabled

2026-12-14: operator disabled daimos-free-cloudflare
(cloudflare-workers-ai/@cf/openai/gpt-oss-20b) after unsuccessful DAS
programming screening at medium and low reasoning effort. Profile
retained with disabled: true. DAIMOS/AGENTS.md also prohibits direct
Pi calls. The earlier minimal inference result is historical evidence,
not a reason to reactivate. Account and authentication unchanged.


## Provider retirement and remaining setup

2026-12-14: Z.AI was removed at operator request. Its DevSpace
profile, browser entry, local Pi model override and stored Pi API key
were removed. DAIMOS/AGENTS.md prohibits dispatch. Historical access
test evidence is retained. ModelScope and Vercel remain disabled
pending authentication and account-verification setup respectively.
No payment activation. All other provider entries retained.


## Reasoning policy

2026-12-14: DAIMOS/AGENTS.md requires at least medium reasoning for
all agent calls and evaluations, including synthetic access checks.
Low, minimal and off are prohibited. Pi and Codex defaults are
medium; explicitly select medium or higher when invoking providers.
Skip models for which the required effort cannot be selected.
Historical low/off test results remain historical observations.


## Inference timeout

2026-12-14: use 1800 seconds total per model request under DAIMOS
policy, with 120 seconds to first token and 90 seconds stream
inactivity. Stop on provider errors. Do not reduce reasoning effort
to fit a deadline. This policy does not alter toolchain test deadlines.
