# What's new in OpenEverest 1.18.0

➡️ **New to OpenEverest?** Get started with our [Quickstart Guide](../quick-install.md).

---

## 🌟 Release highlights

### New operator versions

OpenEverest 1.18.0 adds support for Percona Operator for PostgreSQL (PGO) v3.1.1 ([#3797](https://github.com/openeverest/openeverest/pull/3797)). This operator release lets you upgrade to newer PostgreSQL versions that include numerous CVE fixes. See the [PGO 3.1.1 release notes](https://docs.percona.com/percona-operator-for-postgresql/3.1.1/ReleaseNotes/Kubernetes-Operator-for-PostgreSQL-RN3.1.1.html) for more details.

> **Upgrading from 1.17.0 with SSO enabled?** 1.18.0 includes the SSO security fixes from [1.17.1](OpenEverest-1.17.1-2026-11-13.md), which change identity provider requirements. Review the **Before you upgrade: SSO users** section of the 1.17.1 release notes first.

---

## 📝 Changes

### Added

- [#3797](https://github.com/openeverest/openeverest/pull/3797): Support for PostgreSQL operator (PGO) v3.1.1.

---

## 🚀 Upgrade to OpenEverest 1.18.0

### Using everestctl

```sh
everestctl upgrade
```

### Using Helm directly

Start with an update of Custom Resource Definitions (CRDs):

```sh
helm repo update
helm upgrade --install everest-crds \
    openeverest/everest-crds \
    --namespace everest-system \
    --version 1.18.0 \
    --take-ownership
```

Update OpenEverest itself:

```sh
helm upgrade everest openeverest/everest \
    --namespace everest-system \
    --version 1.18.0
```

---

**Full Changelog**: https://github.com/openeverest/openeverest/compare/v1.17.1...v1.18.0

