# Milestone Verifier

Milestone Verifier is a GenLayer Intelligent Contract project: grant milestones are paid on a team's own progress report; validators fetch the public GitHub release evidence and agree whether the milestone shipped. Consensus is on a closed label only (DELIVERED / PARTIAL / NOT_DELIVERED), stored on-chain as a neutral record.

## Contract
- Network: GenLayer Studio Next (chain 61997), RPC https://studio-dev.genlayer.com/api
- Address: `0x26c92d61a82B616387a1BB9303B463B5C857072D`
- Explorer: https://explorer-studio-dev.genlayer.com/address/0x26c92d61a82B616387a1BB9303B463B5C857072D
- Source: `contracts/milestone_verifier.py`

## Methods
- `verify(repo, milestone)` write
- `get_check(idx)` / `get_count()` view

## Verified result
Demo reads the live contract: records = 1, latest verdict `DELIVERED|v0.121.6 for genlayerlabs/genlayer-studio`.

## Trust model
Validators independently fetch the authoritative evidence and run the LLM judgment; consensus is on a closed label only (leader/validator via `gl.vm.run_nondet_unsafe`). External content is fenced as untrusted data to resist prompt injection. The verdict + evidence URL are stored on-chain.
