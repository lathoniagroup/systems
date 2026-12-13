# systems

Lathonia Systems: sector workspace, open projects and tools.

| | |
|---|---|
| Sector | Systems |
| Kind | sector |
| Default project type | `software` |
| Risk tier | high |
| Physical impact | no |

## Systems in this repository

- `systems.observability`: IoT and observability

## What every pull request here must pass

- Format and lint (software)
- Tests (software)
- Build (software)
- CodeQL code scanning has no high alerts (software)
- Signed commits (any)
- Secret scanning push protection (any)
- Code owner approval (any)
- No new vulnerable or disallowed dependencies (any)
- Sector maintainer approval (any)

Sectors affected through the dependency graph add their own approvals and checks. The **Lathonia gate**
check on each pull request lists exactly what is still missing.

## Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md). Security problems go to
[private vulnerability reporting](https://github.com/lathoniagroup/systems/security/advisories/new), never to an issue.
