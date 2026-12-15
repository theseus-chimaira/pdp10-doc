# DevSpace browser bridge

Host tooling, not part of the PDP-6/PDP-10 target system. Source lives in
DAIMOS/.devspace/browser. Agent budget and delegation policy is in
DAIMOS/AGENTS.md. No paid fallback; Venice is excluded.

## Interface

Run from the DAIMOS checkout through DevSpace exec_command:

```sh
node .devspace/browser/agent.mjs list
node .devspace/browser/agent.mjs manual-new qwen "$HOME/tmp/brief.txt"
node .devspace/browser/agent.mjs manual-read JOB_ID
```

The manual command creates a private local job and returns its provider
URL, prompt file, and expected reply file. An authorized human transfers
the prompt and saves the reply. The bridge never opens the provider URL.
Check free entitlement, terms and data scope before any manual transfer.
The 15 catalog entries are candidates, not verified automated adapters.

Job data and browser profiles live under
`$XDG_STATE_HOME/daimos-devspace-browser-v1` (default:
`$HOME/.local/state/daimos-devspace-browser-v1`). Keep them out of Git. This existing state directory is retained
so saved manual jobs and browser profiles are not orphaned by source
renames. No state migration is performed.

## Local browser adapter

The Playwright dependency is pinned by package.json and package-lock.json.
The example local-adapter configuration is disabled. A trusted local chat
server must explicitly be enabled and known to have no paid backend.
Only literal loopback URLs are supported. Selectors identify the input,
submit button, newly appended response, and its visible completion marker.
WebSockets are blocked; compatible local UIs must support ordinary HTTP.
Origin filtering is not an OS-level network sandbox. Use no untrusted
local UI or remote redirects. External automated adapters are not enabled.

After installing the matching Playwright Firefox runtime, and only after
authorization, run:

```sh
node .devspace/browser/agent.mjs run-local CONFIG PROMPT_FILE
```

No live browser or provider calls were made during V1 preparation.
Generic ACP registration is not used because the installed DevSpace
requires full_access for generic ACP providers. The bridge is a shell tool,
not an autonomous native subagent provider.

## Offline validation

```sh
cd "$HOME/git/daimos-testkit"
node --test tests/host/devspace-browser.test.mjs
```

Tests cover the URL and configuration gates, disabled defaults, catalog,
and the local manual-job round trip. Actual browser execution, selectors,
provider login and external automation permissions remain unverified.
