<!-- TEMPLATE: fill in each section for this repo, then delete this line. -->

# AGENTS.md

Rules for AI coding agents working in this repo. Also read the org-wide rules in
`../.github/AGENT_RULES.md` (online:
<https://github.com/helix-bedrock/.github/blob/main/AGENT_RULES.md>). Where they
disagree, this file wins for this repo.

## What this repo is

<What it does, what it does not do, and who uses it.>

## Commands

```bash
go build ./...
go vet ./...
golangci-lint run
go test -race ./...
go test -run=^$ -bench=. -benchmem ./...   # benchmarks
```

## Layout

<Main packages and what each one owns.>

## No hard-coded values (strict)

No raw strings, keys, IDs or numbers for things that have a name: use typed values, or one named
constant in the package that owns them. Values belong to their type as fields and methods, come from
the game data or a rule, and have one source; no copied code and no special cases. What a server
owner may want to change goes in the config. Never add a new one, fix what you touch. Full rule:
"No hard-coded values" in `../.github/AGENT_RULES.md`.

## Invariants: do not break these

<!-- Things that must stay true. Examples:
1. This package never imports the engine.
2. Decoding never allocates more than the input size.
3. The on-disk format matches BDS byte for byte. -->

1. <...>

## Gotchas

<Non-obvious traps: generated files, test data, platform quirks.>
