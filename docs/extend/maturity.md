# Maturity levels

Every [provider](providers.md), [plugin](generic-plugins.md) and [monitoring extension](monitoring-extensions.md) has a maturity level. It tells you how safe it is to rely on what the extension **offers**, not how much it offers. It applies to the whole solution: the extension together with the operator, engine or backend behind it.

The [Plugin Hub](hub.md) shows the level of each extension.

## The levels

| | Alpha | Beta | Stable |
|---|---|---|---|
| **What it is** | Experimental | Feature rich, with stable APIs | Running in production |
| **Use in production** | No | Not recommended | Yes |
| **APIs and parameters** | May change or be removed at any time | Breaking changes only with documented migration steps | Backward compatible. Deprecated before removal |
| **Upgrades** | Not guaranteed | Supported from the previous release | Supported and tested from the previous release |

:::note

**Stable does not mean feature complete.** A Stable extension can lack features, for example backups or point-in-time recovery. They are listed as limitations, and what the extension does offer is safe to run.

:::

## Requirements

### Alpha

Every new extension starts as Alpha.

### Beta

- The main use case works end to end, from installation to removal.
- End-to-end tests run in CI.
- Capabilities and limitations are documented.

### Stable

Everything required for Beta, and:

- The extension runs in production, and its maintainers can show it. The production record of the underlying operator or engine does not count.
- There are no known data loss or security issues without a fix or a documented workaround.
- Upgrades from the previous release are tested in CI.
- Named maintainers handle bugs and security fixes.

Stable does not require a particular version number: a `0.x` release can be Stable. The compatibility rules above apply to it all the same.

## Change the level

The level is the `metadata.maturity` field of the extension's entry in the [hub catalog](https://github.com/openeverest/hub). Its maintainers change it with a pull request that shows how the requirements are met. An extension that no longer meets them moves back down the same way.

An extension that is going away is marked `deprecated`. It gets no new features, and its maintainers name a replacement or an end date.

:::note

Maturity is not the same as a release channel. The `stable` and `edge` channels in the hub catalog separate releases from pre-releases, so an Alpha extension can publish to the `stable` channel.

:::
