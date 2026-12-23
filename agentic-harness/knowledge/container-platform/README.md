# Container platform knowledge register

Official reference entry points. Use only those relevant to the installed environment, confirm current version and capabilities at use time, and record source URL, relevant section, date and limitations. Public documentation needs no runtime credentials. Do not send private infrastructure details to public searches.

| Reference | Publisher | Purpose |
|---|---|---|
| [Docker documentation](https://docs.docker.com/) | Docker | Engine, CLI, Compose, Build and security documentation |
| [Docker build best practices](https://docs.docker.com/build/building/best-practices/) | Docker | Reproducible, lean images and pinning/update trade-offs |
| [Kubernetes concepts](https://kubernetes.io/docs/concepts/) | Kubernetes project | Orchestration, workloads, configuration and security |
| [Kubernetes Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) | Kubernetes project | Secret handling and permissions |
| [Kubernetes persistent volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) | Kubernetes project | State, storage lifecycle and reclaim behavior |
| [Open Container Initiative](https://opencontainers.org/) | OCI | Image/runtime/distribution specifications |
| [Podman documentation](https://docs.podman.io/) | Podman project | Alternative container runtime and tooling |
| [Nomad documentation](https://developer.hashicorp.com/nomad/docs) | HashiCorp | Alternative scheduler and orchestration |
| [OpenTelemetry documentation](https://opentelemetry.io/docs/) | OpenTelemetry project | Telemetry and instrumentation |

These links identify sources to consult, not required technologies or confirmation that specific features are available. No generic container MCP integration is required or presumed. If an approved MCP is actually exposed by the provider, discover its schema, security model and limits. Otherwise use authorized official documentation and version-matched tools. Do not install tools, expose daemon sockets or introduce credentials merely to satisfy profile readiness.

Runtime inventory and diagnostic evidence belong in the authorized project evidence store, sanitized and scoped to the assessment. Never store customer data, secret values or live credentials here.
