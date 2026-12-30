# Assess an installation

`openeverest-v1-to-v2 assess` reads the v1 installation and reports what blocks its upgrade to v2, and what to look out for. It changes nothing, so run it as often as you like, long before the upgrade.

```sh
openeverest-v1-to-v2 assess
```

It exits with:

- `0` when nothing blocks the upgrade;
- `2` when something does;
- `1` when it can't assess the installation, for example when it can't reach the cluster or the Plugin Hub index.

`plan` and `prepare` run the same checks, and `switch` runs them again until it removes v1. A blocker that appears between two phases stops the next one.

## What assess checks

- **The installation**: the v1 Helm release, its version (1.17.0 or later), and databases outside the DB namespaces.
- **Each engine**: its operator in every DB namespace, and the provider release that will take the engine over.
- **Each database**: its state, the operations under way, its backup storages, its monitoring, and whether the chosen provider release admits it as it is.
- **The cluster's API**: API groups whose discovery fails, APIServices that aren't available, and admission webhooks without a ready Service. These are warnings: `switch` works around them, but they are problems of the cluster.
- **GitOps**: Argo CD, Flux or Rancher Fleet applying v1's objects.

### How the provider release is chosen

For each engine in use, `assess` picks the newest release of its provider in the [Plugin Hub](../../extend/hub.md) index that:

1. runs on the OpenEverest v2 this version of the tool installs;
2. bundles the operator minor version every DB namespace runs in v1, at the same patch or later;
3. keeps every database's CR version inside that operator's window;
4. has a bundle for every engine build in use;
5. is at or above the oldest release adoption is known to work with, which the tool carries for each engine;
6. isn't marked as broken for adoption in the Plugin Hub index.

It reports the release chosen for each engine, or why none qualifies, with the reason for every release it considered. The same applies to monitoring-pmm when a database is monitored.

| Flag | Description |
| --- | --- |
| `--provider <engine>=<version>` | Use this release of an engine's provider instead of the newest. Engines: `pxc`, `psmdb`, `postgresql`, and `pmm` for monitoring. Every rule but the adoption floor still applies, and a pin below the floor gives the warning `ProviderPinBelowFloor`. A release the index marks broken for adoption can't be pinned. Repeat for several engines. |
| `--index <file or URL>` | Read the Plugin Hub index from here instead of `https://raw.githubusercontent.com/openeverest/hub/main/index/index.json`. |
| `--charts <directory>` | Read the provider charts from this directory, as `helm pull` saves them (`<chart>-<version>.tgz`), instead of their registry. |

`plan` takes the same flags, and records its choice in `lock.json`. From `switch` on, the choice is frozen.

## Read the report

The report lists the installation, the engines, the provider releases and the databases, then the names that change and those a migrated installation keeps, then every finding with a remedy, grouped by what it is about. For example:

```text
OpenEverest v1 1.17.1: Helm release everest in everest-system, revision 2, deployed.
DB namespaces: a-team, everest.

ENGINE      OPERATOR        PROVIDER                               DATABASES  BLOCKERS  WARNINGS
postgresql  3.1.0           provider-percona-postgresql 0.8.0      1          0         0
psmdb       1.23.1          provider-percona-server-mongodb 0.7.0  1          0         0
pxc         1.19.0, 1.20.0  none                                   2          2         0

Provider releases, from the index https://raw.githubusercontent.com/openeverest/hub/main/index/index.json, generated 2026-12-19T05:44:50Z, for OpenEverest contract versions 2.0.0-alpha.2 to 2.0.0-alpha.2:
  postgresql  provider-percona-postgresql 0.8.0: the newest release, and it meets every rule.
  psmdb       provider-percona-server-mongodb 0.7.0: the newest release, and it meets every rule.
  pxc         none: no release meets every rule.
  pmm         monitoring-pmm 0.1.2: the newest release, and it meets every rule.

DATABASE           ENGINE      VERSION    CRVERSION  STATUS  PROVIDER                               BLOCKERS  WARNINGS
a-team/mig-pxc     pxc         8.4.8-8.1  1.20.0     ready   none                                   0         0
everest/mig-pg     postgresql  17.11.1-3  3.1.0      ready   provider-percona-postgresql 0.8.0      1         0
everest/mig-psmdb  psmdb       7.0.43-23  1.23.1     paused  provider-percona-server-mongodb 0.7.0  2         0

Names that change, and those a migrated install keeps:
V1                                                               V2                                                                CHANGE                                         WHY
Namespace everest-system                                         Namespace everest-system                                          kept                                           v2 runs where v1 ran: the server's Service and Ingresses are there, and keep their addresses.
Helm release everest-system/everest                              Helm release everest-system/everest-system                        not carried over; v1's deleted at switch       switch takes v1's release apart object by object, and installs v2's core chart as a release named after the namespace.
Secret everest-system/everest-accounts                           Secret everest-system/openeverest-accounts                        copied at switch; v1's deleted at finalize     the users and their passwords: each v1 hash keeps its salt, and is rehashed at the user's next login.
Secret everest/everest-secrets-mig-psmdb                         Secret everest/mig-psmdb-credentials                              copied at adopt; v1's deleted at finalize      the database users' credentials, which the provider has the operator read under v2's name; finalize deletes v1's once the cluster no longer reads it.
Kind DatabaseCluster.everest.percona.com                         Kind Instance.core.openeverest.io                                 converted at adopt; v1's deleted at finalize   adopt makes an Instance of each database, under its name.

Engine pxc:
  blocker  OperatorVersionsDiffer: percona-xtradb-cluster-operator runs different minor versions in the DB namespaces: 1.19.0 in a-team, 1.20.0 in everest. v2 runs one operator per engine for the whole cluster.
           Remedy: In v1, upgrade the operator in the namespaces that are behind, so that each DB namespace with databases of the engine runs the same minor version, then run assess again.

Database everest/mig-psmdb:
  blocker  Paused: The database is paused.
           Remedy: Resume it in v1 and wait until it is ready, then run assess again.
  blocker  ResourcesBelowProviderMinimum: provider-percona-server-mongodb 0.7.0 admits an engine with a CPU limit of at least 600m, a memory limit of at least 512M and a storage size of at least 1G; the database has a CPU limit of 500m.
           Remedy: In v1, raise its CPU limit to at least 600m. Then run assess again.

Result: the upgrade is blocked (7 blockers, 3 warnings).
```

The example is shortened, and the versions in it are only examples. Each finding has:

- a **severity**: a `blocker` stops the upgrade, a `warning` doesn't;
- a **code**, such as `Paused`. Codes don't change between releases of the tool, and each always has the same severity, so scripts can rely on them;
- a **message**, which says what was found and where;
- a **remedy**, which says what to do, or that nothing can be done. No remedy suggests deleting data.

An engine's blocker blocks each of its databases. Fix the blockers in v1, then run `assess` again.

## Reports and JSON output

Every phase writes a report, `<phase>.json`, to the work directory, such as `assess.json`:

| Field | Content |
| --- | --- |
| `schemaVersion` | The version of the report's format. |
| `tool` | The version of the tool. |
| `phase` | The phase. |
| `cluster` | The kubeconfig context, the API server, the UID of the `kube-system` namespace, and v1's namespace and release. The tool refuses a work directory of another cluster. |
| `startTime`, `endTime` | When the phase ran. |
| `result` | `succeeded`, `failed` or `blocked`. |
| `error` | The error, when the phase didn't succeed. |
| `failure` | For a failed step: `phase`, `step`, `what` failed, the state of the `databases`, `rerunSafe`, and the `next` command. |
| `payload` | What the phase found or did. For `assess`, the assessment below. |

With `--json`, a phase prints its payload as JSON on stdout, and its progress on stderr. The assessment has:

| Field | Content |
| --- | --- |
| `blocked` | Whether anything blocks the upgrade. |
| `findings` | The findings about the installation. |
| `engines[]` | Per engine: `engine`, `operatorVersions`, the chosen `provider` (`name`, `version`), its `findings`, and `blocked`. |
| `databases[]` | Per database: `namespace`, `name`, `engine`, `engineVersion`, `crVersion`, `status`, `provider`, `findings`, and `blocked`, which counts its engine's blockers too. |
| `providers` | The index read (`index`), the OpenEverest contract versions targeted (`contract`), and per engine (`selections[]`) the release chosen, the adoption floor, and every release considered with the rules it breaks (`ContractWindow`, `OperatorVersion`, `CRVersionWindow`, `EngineBuilds`, `AdoptionFloor`, `AdoptionStatus`). |
| `inventory` | What `assess` read from v1: releases, DB namespaces, operators, databases, backup storages, monitoring configs, backups, restores and data imports. |

Each finding is an object with `code`, `severity` (`blocker` or `warning`), `message` and `remedy`. For example, to list every blocker with where it is:

```sh
openeverest-v1-to-v2 assess --json 2>/dev/null | jq -r '
  (.findings[] | ["installation"] + [.]),
  (.engines[] | .engine as $e | .findings[] | ["engine " + $e] + [.]),
  (.databases[] | (.namespace + "/" + .name) as $d | .findings[] | [$d] + [.])
  | select(.[1].severity == "blocker") | "\(.[0])\t\(.[1].code)\t\(.[1].message)"'
```

`assess --json` still exits with 2 when the upgrade is blocked.

## Blockers and their workarounds

### Installation

| Code | Meaning | Workaround |
| --- | --- | --- |
| `NoRelease` | No v1 Helm release by the name and in the namespace given. | Leave `--release` out, so that the tool finds the release of v1's chart, or pass its name. If v1 is in another namespace, pass `--namespace`. |
| `ReleaseNotDeployed` | The last revision of the v1 release isn't deployed: an install or upgrade failed or is under way. | Finish or roll back the v1 install or upgrade. |
| `V1VersionUnknown` | The release's chart version isn't a version. | Check that the release is of v1's chart, `openeverest`, and pass it with `--release`. |
| `V1TooOld` | v1 is older than 1.17.0. | Upgrade v1 to 1.17.0 or later with `everestctl upgrade`. |
| `DatabaseOutsideDBNamespaces` | A namespace that isn't a DB namespace has DatabaseClusters. Removing v1 would remove them. | Make it a DB namespace: `kubectl label namespace <namespace> app.kubernetes.io/managed-by=everest`. |

### Engines and operators

| Code | Meaning | Workaround |
| --- | --- | --- |
| `OperatorVersionsDiffer` | The DB namespaces run different minor versions of the engine's operator. v2 runs one operator per engine for the whole cluster. | In v1, upgrade the operator in the namespaces that are behind. |
| `OperatorUpgradeInProgress` | OLM is upgrading the operator in a DB namespace. | Wait until OLM is done. |
| `OperatorNotReady` | The operator's ClusterServiceVersion isn't `Succeeded`. | Fix the operator in v1. |
| `NoProviderRelease` | No release of the engine's provider meets every rule. The message says why for each release. | Follow the remedy. Most often: upgrade v1's operators to the minor version the newest provider release bundles. Otherwise wait for a release, or see [PostgreSQL provider release](#postgresql-provider-release). |
| `CRVersionOutsideWindow` | A database's CR version is outside the window of the operator the provider release bundles. | If it is older, upgrade its CRD version in v1, in the settings of its namespace. If it is newer, wait for a provider release whose operator manages it. |

### Databases

| Code | Meaning | Workaround |
| --- | --- | --- |
| `UnknownEngine` | The database's engine isn't one of v1's: `pxc`, `psmdb`, `postgresql`. | None. Check the DatabaseCluster's `spec.engine.type`. |
| `PerconaClusterMissing` | The Percona custom resource of the database doesn't exist. | Find out in v1 why it is missing. |
| `Paused` | The database is paused. | Resume it in v1 and wait until it is ready. |
| `NotReady` | The database, or its Percona custom resource, isn't ready. | Wait until it is ready, or fix it in v1. |
| `BackupInProgress`, `RestoreInProgress`, `DataImportInProgress` | v1 is taking or deleting a backup, restoring, or importing data. | Wait until v1 is done. |
| `EngineBuildNotBundled` | The provider release has no bundle for the database's engine build: v2 doesn't support that version. | In v1, upgrade the database to a build the release supports (the remedy lists them), or wait for a release that supports it. |
| `ResourcesBelowProviderMinimum` | The CPU or memory limit, or the storage, is below what the provider release admits. | In v1, raise it to the minimum the message gives. Storage can grow when its storage class allows volume expansion. |
| `NotAdmittedByProvider` | The provider release refuses the database for its name, its number of members or its config servers. | For members and config servers, scale them in v1 as the remedy says. A name can't change in place: restore a backup into a new database with a valid name in v1. |
| `SplitHorizonDNS` | The database uses split-horizon DNS, which v2 doesn't support. | None in place. v1 can't turn it off for an existing database, so the installation stays on v1 while this database uses it. To move the data to a database without it, restore a backup of it into a new database in v1. |
| `AzureBackupStorage` | A backup schedule, enabled or not, or the enabled point-in-time recovery of the database writes to Azure Blob Storage, which v2 doesn't support. | See [Azure Blob Storage](#azure-blob-storage). |
| `GCSStorage` | A backup schedule or the point-in-time recovery of a MongoDB or PostgreSQL database writes to Google Cloud Storage, which v2's backups of those engines don't support yet. | See [Google Cloud Storage](#google-cloud-storage). |
| `PMM2Monitoring` | The database is monitored by a PMM 2 server, which v2 doesn't support. | See [Monitoring](#monitoring). Ignorable. |
| `NoMonitoringRelease` | The database is monitored, and no release of monitoring-pmm can take its monitoring over. | See [Monitoring](#monitoring). Ignorable. |
| `NoRecentBackup` | Raised by `prepare`: no successful backup newer than `--max-backup-age`, and `prepare` doesn't take one. | Take a backup in v1, or pass `--take-backups` to `prepare`. A database without a backup storage can't have one taken. Ignorable. |

### Warnings

Warnings don't stop the upgrade, but read them:

| Code | Meaning |
| --- | --- |
| `NoDatabases` | v1 manages no databases. The upgrade still replaces v1 with v2. |
| `OperatorNotFound` | A DB namespace with databases of the engine has no ClusterServiceVersion of its operator. |
| `AzureBackups`, `GCSBackups` | Backups of the database are kept in Azure Blob Storage, which v2 won't list or restore, or in Google Cloud Storage, which v2 lists but can't restore MongoDB or PostgreSQL from yet. Their data stays where it is. Take a new backup to S3 storage in v1 first. |
| `UnusedAzureBackupStorage`, `UnusedPMM2Monitoring` | An Azure backup storage, or a PMM 2 monitoring config, that no database uses. It isn't carried over. |
| `PMMVersionUnknown` | `assess` couldn't learn the version of the database's PMM server. Run `assess` where it can reach the server, or check that the server is PMM 3 yourself. |
| `ProviderPinBelowFloor` | `--provider` pins a release below the oldest one adoption is known to work with. The remedy says what that release does to the clusters. |
| `UnusedProviderPin` | `--provider` pins an engine no database uses. The pin is ignored. |
| `GitOpsManaged` | Argo CD, Flux or Rancher Fleet applies v1 objects the upgrade removes or changes. Pause it for them before the upgrade, and replace those objects in Git with the v2 objects of `plan/` before you resume it. |
| `APIGroupDiscoveryFailed`, `APIServiceUnavailable`, `WebhookServiceUnavailable` | Part of the cluster's API is broken already. Nothing blocks the upgrade, but fix the cluster. |

### Azure Blob Storage

v2 has no Azure Blob Storage backup storage. A database that writes backups to Azure blocks the upgrade (`AzureBackupStorage`).

In v1, point the database's backup schedules and point-in-time recovery at an S3 storage, or remove those schedules and turn point-in-time recovery off. Then take a new backup to S3, so that v2 has a backup it can restore. Backups already in Azure stay there: v2 won't list or restore them (`AzureBackups`).

### Google Cloud Storage

v2 can't back MongoDB or PostgreSQL databases up to Google Cloud Storage, or restore them from it, yet. A MongoDB or PostgreSQL database that writes to it blocks the upgrade (`GCSStorage`). PXC databases aren't affected.

In v1, point the database's backup schedules and point-in-time recovery at Amazon S3 or another S3-compatible storage, or remove those schedules and turn point-in-time recovery off. Then take a new backup there. Backups already in Google Cloud Storage stay there (`GCSBackups`).

### Monitoring

v2 supports PMM 3 only. `assess` asks each PMM server its version (`GET /v1/version`, with the monitoring config's API key; it only reads). A server whose URL names a Service of the cluster is reached through a port-forward, which needs permission to create `pods/portforward` in its namespace.

- **A PMM 2 server** blocks each database it monitors (`PMM2Monitoring`). Upgrade the PMM server to PMM 3, or turn monitoring off for the database in v1. With `--ignore-blocker=PMM2Monitoring`, the database is upgraded without monitoring.
- **No release of monitoring-pmm can take monitoring over** (`NoMonitoringRelease`) until a release built for the target OpenEverest is published ([monitoring-pmm#27](https://github.com/openeverest/monitoring-pmm/issues/27)). Until then, turn monitoring off for the database in v1, or pass `--ignore-blocker=NoMonitoringRelease` to upgrade the monitored databases without monitoring; `plan` notes it on each. Set monitoring up again in v2 afterwards.

### PostgreSQL provider release

provider-percona-postgresql 0.8.0 is the first release with what adoption needs, but its adoption creates a schema named `postgres` in each database, which comes before `public` in the `postgres` user's default `search_path` (`"$user", public`): from then on, tables and other objects that user creates or looks up without a schema name go to `postgres`, not `public` ([provider-percona-postgresql#152](https://github.com/openeverest/provider-percona-postgresql/issues/152)). So the tool doesn't choose it by itself, and PostgreSQL databases block with `NoProviderRelease` until a fixed release is out.

To upgrade with 0.8.0 anyway, pin it, and accept the warning `ProviderPinBelowFloor`:

```sh
openeverest-v1-to-v2 assess --provider postgresql=0.8.0
openeverest-v1-to-v2 plan --provider postgresql=0.8.0
```

After adoption, in each database, drop that schema where it is empty, or set the user's search path to `public`, and check the applications that connect as `postgres`:

```sql
DROP SCHEMA postgres;                          -- where it is empty
ALTER ROLE postgres SET search_path = public;  -- or this
```

The same pin works for any engine when you have checked that adoption works with a release below the floor. It can't pin a release the Plugin Hub index marks as broken for adoption.

## Ignoring a blocker

`--ignore-blocker=<code>` has the upgrade proceed despite the blockers of that code. Only these may be ignored, each with a known outcome that the reports record:

| Code | Outcome |
| --- | --- |
| `NoMonitoringRelease` | The monitored databases are upgraded without monitoring. |
| `PMM2Monitoring` | The database is upgraded without monitoring. |
| `NoRecentBackup` | The database is upgraded without a recent backup. |

Every other blocker guards the data or the handover of the databases, and can't be ignored; the tool refuses the flag for it. Repeat the flag for several codes, and pass it to every phase, or to `run`:

```sh
openeverest-v1-to-v2 run --ignore-blocker=NoMonitoringRelease --ignore-blocker=NoRecentBackup
```
