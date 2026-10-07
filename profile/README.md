# Riverbase

Domain-driven development kit for services that own their commands, queries, and long-running work.

The public libraries are [riverbase](https://github.com/riverbase-io/riverbase) and [riverbeam](https://github.com/riverbase-io/riverbeam).

## riverbase

Command and query kernel for domain applications, on axum, Diesel, and Postgres.

A domain owns aggregates, commands, and queries. Collection commands use `:post`. Object commands use `:exec`. Reads use `.list`, `.item`, and `.meta`. The HTTP portal adds OIDC, Casbin, OpenAPI, websockets, and RxDB. Media files, a worker tracker, and form templates are separate crates on the same kernel.

Configuration is a `riverbase.toml` file plus `RIVERBASE_` environment variables. Errors carry a stable code and a problem-details type.

## riverbeam

AI application server built on riverbase.

One invocation bootstraps a session and run, checks quota and audit, builds memory and retrieval context, dispatches an agent, and streams the result. Persistence is Postgres schema `ref_beam`. Workers take tasks from NATS. Security rules evaluate beside the pipeline.

## Contact

[riverbase.io](https://riverbase.io) · [contact@riverflow.solutions](mailto:contact@riverflow.solutions)
