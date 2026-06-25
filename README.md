# Filecoin Immunefi Scope Monorepo

Public meta-repository for working with the Filecoin Immunefi in-scope codebase as one checkout.

This repository tracks upstream scoped repositories as Git submodules. It does not vendor or modify upstream code by default.

Immunefi scope:

- https://immunefi.com/bug-bounty/filecoin/scope/
- https://immunefi.com/bug-bounty/filecoin/resources/

Usage:

```sh
git clone --recurse-submodules https://github.com/Kuhai9801/filecoin-scope-monorepo.git
```

If already cloned:

```sh
git submodule update --init --recursive
```

Important:

- Re-verify live Immunefi scope before submission-oriented work.
- This repo is a convenience workspace. Upstream repositories remain authoritative.
- The `lotus/miner` scoped asset is represented by the `integrations/lotus` submodule; `miner` is a path inside that repository.
- The current commit pins are the upstream default-branch heads at the time this meta-repo was created.
