# Sandbox and Cloud Execution

## Interview terms

- **Sandbox** — An execution boundary that constrains what a process can access, such as filesystem paths, network destinations, or host services.
- **Remote execution** — Running commands on another machine. Check what the remote environment exposes through mounts, credentials, and network access.
- **Git worktree** — An additional checkout attached to the same repository. It isolates working files for parallel changes while sharing repository metadata and providing no process isolation.

## What to verify

- Know which directories are writable, what network egress is allowed, and which services are reachable.
- Inject narrowly scoped secrets only where needed. Keep them out of prompts, logs, and exported artifacts.
- Pin dependencies or record the environment so checks can be reproduced. Preserve the resulting diff, test output, and any artifacts needed for review.
- Local execution is convenient for interacting with existing services. Remote environments can give each task a clean setup and reproducible dependencies.

Related: [Permissions](Permission_Safety.md) · [Multi-agent orchestration](Multi-Agent_Orchestration.md)
