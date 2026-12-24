# Riverbase

Domain-driven development kit for services that own their commands, queries, and long-running work.

The public libraries are [riverbase](https://github.com/riverbase-io/riverbase) and [riverbeam](https://github.com/riverbase-io/riverbeam). The documentation is at [riverbase.io](https://riverbase.io).

## riverbase

Command and query kernel for domain applications, on axum, Diesel, and Postgres.

A domain owns aggregates, commands, and queries. Collection commands use `:post`. Object commands use `:exec`. Reads use `.list`, `.item`, and `.meta`. The HTTP portal adds OIDC, Casbin, OpenAPI, websockets, and RxDB. Media files, a worker tracker, and form templates are separate crates on the same kernel.

Configuration is a `riverbase.toml` file plus `RIVERBASE_` environment variables. Errors carry a stable code and a problem-details type.

## riverbeam

AI application server built on riverbase. Agents run on [rig-core](https://rig.rs).

One invocation bootstraps a session and run, checks audit and quota, runs the security checks, builds context from memory and retrieved knowledge, dispatches an agent, and streams the result. Its tables live in one Postgres schema, `riverbeam` by default. Agent runs are queued there as rows, which workers claim; NATS carries the hints that wake the workers.

## GitHub Actions

| Action | What it installs on the runner |
| --- | --- |
| [action.setup-flctl](https://github.com/riverbase-io/action.setup-flctl) | `flci`, the CI build of flctl: builds, releases, and publishes a project from its `.flows/` files, and mounts a workspace of git repositories |
| [action.setup-rfctl](https://github.com/riverbase-io/action.setup-rfctl) | `rfci`, the CI build of rfctl, the infrastructure operator tool. It needs a token that can read rfctl's releases |

## Contact

[riverbase.io](https://riverbase.io) · [contact@riverflow.solutions](mailto:contact@riverflow.solutions)
