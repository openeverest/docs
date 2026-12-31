# What's new in OpenEverest 2.0.0

OpenEverest 2 is a single control plane for data on Kubernetes: databases, caches, vector stores, object storage and AI models, behind one UI, one API and one access model. OpenEverest 1 ran three database engines. OpenEverest 2 can run any technology that someone writes a provider for.

2.0.0 is the first OpenEverest 2 release for production use, and OpenEverest 1.x installations can be upgraded to it in place.

New to OpenEverest? Start with the [Quickstart](../quick-install.md).

## What OpenEverest 2 is

OpenEverest 2 has a small core and leaves the rest to extensions that you choose:

- The **core** has the UI, the API, sign-in, access control, backups and the lifecycle of every instance. It doesn't know how to run any particular technology.
- A **provider** teaches the core one technology, usually by driving a Kubernetes operator that already exists.
- A **plugin** adds features on top, such as metrics, logs or a data browser.
- A **monitoring integration** connects your instances to the monitoring system you already run.

```mermaid
graph LR
  U[UI, API, CLI, GitOps] --> C[OpenEverest core]
  C --> P[Providers]
  C --> G[Plugins]
  C --> M[Monitoring integrations]
  P --> W[(Databases, caches, storage, AI models)]
```

You find and install all of them from the [Plugin Hub](../extend/hub.md), which is part of the OpenEverest UI.

## What changed from OpenEverest 1

| OpenEverest 1 | OpenEverest 2 |
| --- | --- |
| MySQL, MongoDB and PostgreSQL, built into the core | Any technology, added by installing a provider |
| A new engine or engine feature needs an OpenEverest release | Providers are released on their own schedule |
| `DatabaseCluster` | `Instance`, the same resource for every technology |
| Forms written for each engine | Forms generated from what the provider supports |
| Comes with a monitoring stack | Connects to the monitoring you already have |
| New features go into the core | Plugins add pages, tabs and APIs without changing it |

See [Architecture](../concepts/architecture.md) for how the parts fit together.

## What it means for you

### Platform engineers: it fits the platform you have

- **Install and manage it your way.** Everything is a Kubernetes resource, so Helm, Argo CD, Flux and `kubectl` all work, for OpenEverest itself and for the instances it runs.
- **Offer data services as self-service.** Publish [presets](../administer/instance_presets.md) with the sizes and settings you support, and let teams create instances only from those.
- **One access model for everything.** Connect your identity provider, and grant access [down to a single instance](../administer/rbac.md). It works the same for every technology you add.
- **Keep your monitoring.** OpenEverest installs no monitoring stack. It [connects instances](../use/monitoring.md) to yours, and exposes [metrics](../reference/metrics.md) about the whole fleet.
- **Know who did what.** [Lifecycle events](../administer/events.md) record changes from the UI, the API, `kubectl` and GitOps tools. Add the audit plugin to keep and search them.

### DBAs: the same operations on every engine

- **No surprise restarts.** When a provider upgrade needs to restart a database or take it down, it [waits for your approval](../use/manage_instances.md#maintenance-and-disruptive-changes), unless you allow it in advance.
- **One way to back up and restore.** Schedules, retention and restores [work the same way](../backups_and_restore/AboutBackups.md) across engines, and so does point-in-time recovery where the provider supports it. Restore in place, or into a new instance.
- **The operators you trust are still there.** Providers drive established Kubernetes operators, and you can still tune the engine's own configuration.
- **Problems are explained.** An instance tells you why it isn't healthy, for example that a pod can't be scheduled or keeps crashing.

### Developers: name it, click Create

- **Get a database without learning Kubernetes.** Pick a preset, name the instance and create it. When you need more control, every option the provider offers is in the same form.
- **One place for the whole stack.** The database, the cache, the vector store and the model your application calls are created and managed the same way.
- **Work with your data where it runs.** Plugins add metrics, logs, database users and data browsing to the instance page.
- **Automate it.** Use the [REST API](../API.md), the new `openeverest` CLI or plain YAML.

### Extension builders: add a technology without touching the core

- **Write a provider** with the [Provider SDK](../extend/providers.md). You describe the technology and its options, and OpenEverest gives you the UI, the API, access control and the backup workflow.
- **Write a plugin** when you want to add a feature rather than a technology. [Generic plugins](../extend/generic-plugins.md) can add pages, tabs and a backend of their own.
- **Release when you want** and publish to the [Plugin Hub](../extend/hub.md#publishing-an-extension), whether your extension is open source or commercial.

## What you can run

Production-ready providers cover relational, document, key-value and analytical databases, including every engine OpenEverest 1 supported. The catalog goes further, into search, graph and vector databases, object storage and AI model serving. Many of these are at an earlier stage and ready for you to try.

Providers, plugins and integrations are released separately from OpenEverest, and each has its own [maturity level](../extend/maturity.md). The Plugin Hub shows it, along with what each one supports. Check it before you use an extension in production.

## Upgrade from OpenEverest 1

The `openeverest-v1-to-v2` tool upgrades OpenEverest 1.17 or later in place. Your databases keep running and keep their data, and your accounts, access policies, backup storages and schedules move with them.

1. The tool checks your installation and shows what will change, before it changes anything.
2. It replaces the OpenEverest 1 control plane. No database restarts, and you can still roll back.
3. It hands your databases over to OpenEverest 2 one at a time. Each one restarts once.

Before you start:

- **You can't roll back once the first database is handed over.** Start with a small one.
- **Point-in-time recovery starts again.** OpenEverest 2 can't recover a database to a moment before its handover, or before its first backup under OpenEverest 2.
- **Some databases can't be upgraded as they are**: those that back up to Azure Blob Storage, MongoDB and PostgreSQL databases that back up to Google Cloud Storage, those monitored by PMM 2, and those with split-horizon DNS. Most have a [workaround](../upgrade/from_v1/assess.md#blockers-and-their-workarounds).

Rehearse on a copy of your installation first. Follow [Upgrade from OpenEverest v1](../upgrade/from_v1/upgrade_from_v1.md), and read its [known issues](../upgrade/from_v1/known_issues.md).

### OpenEverest 1 support

You don't have to upgrade today. OpenEverest 1 stays supported for another year:

| When | What happens |
| --- | --- |
| Until 31 March 2027 | OpenEverest 1 is supported as before. |
| From 31 March 2027 | Maintenance mode: security patches and critical fixes only. |
| 31 December 2027 | End of life. No further releases. |

## Known limitations

- OpenEverest 1 and 2 can't run in the same cluster.
- Upgrading a pre-release of OpenEverest 2 to 2.0.0 isn't supported. Install 2.0.0 on a fresh cluster.
- The topology of an instance can't be changed after you create it.
- Presets are created with `kubectl` or shipped with a provider. In the UI you can only use them.

See [Known limitations](../reference/known_limitations.md) for the rest.

## Install

```bash
helm install openeverest oci://ghcr.io/openeverest/charts/openeverest \
  --version 2.0.0 \
  --namespace openeverest-system --create-namespace
```

Then open the Plugin Hub in the UI and add your first provider. The [Quickstart](../quick-install.md) walks you through it, and there are guides for [Helm](../install/install_everest_helm_charts.md) and [Argo CD](../install/install_with_argocd.md).

## Thank you

More than 50 people have contributed code to the OpenEverest core since the first developer preview in May. Others tested the previews, reported issues, and built providers and plugins. Thank you.

To take part, [write an extension](../extend/index.md), [contribute](../contribute.md) or [get in touch](../get-help.md).

## Detailed changes

These notes describe OpenEverest 2 as a whole. For individual changes, see the notes of each pre-release: [Release Candidate 1](OpenEverest-2.0.0-rc.1-2026-12-30.md), [Alpha 2](OpenEverest-2.0.0-alpha.2-2026-12-18.md), [Alpha 1](OpenEverest-2.0.0-alpha.1-2026-11-20.md), and Developer Previews [4](OpenEverest-2.0.0-dev.4-2026-10-07.md), [3](OpenEverest-2.0.0-dev.3-2026-09-17.md), [2](OpenEverest-2.0.0-dev.2-2026-08-14.md) and [1](OpenEverest-2.0.0-dev.1-2026-05-29.md).
