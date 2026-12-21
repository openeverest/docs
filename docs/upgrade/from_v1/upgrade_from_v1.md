# Upgrade from OpenEverest v1

`everest-v1-to-v2` upgrades an OpenEverest v1 installation to v2 **in place**. The databases keep running and keep their data: the tool removes the v1 control plane, installs OpenEverest v2 and the providers that take over each engine, and then has each provider adopt the database clusters v1 created. Nothing is copied: the Percona clusters, their volumes, their credentials and their backups stay where they are.

To move databases into another cluster instead, use the [Migrations plugin](https://github.com/openeverest/plugin-migrations), which copies the data into new instances.

:::warning[Preview]

OpenEverest v2 is still a preview — a [Developer Preview](https://openeverest.io/blog/v2-developer-preview-release/) followed by Alpha releases. It isn't feature-complete and isn't meant for production. Upgrade a copy of your installation first, and read [Known issues](#known-issues) before you start.

:::

The pages of this section:

- this page: prerequisites, the tool, the phases, what restarts, rollback and known issues;
- [Assess an installation](assess.md): reading the `assess` report and its JSON, and what to do about each blocker;
- [Backups after the upgrade](backups.md): what happens to backups and point-in-time recovery, how to restore v1's backups, and how to recover to a point in time before the upgrade.

## How it works

The upgrade runs in phases. Each phase is a command of the tool, and each one checks what the phase before it left:

| Phase | What it does | Changes the cluster |
| --- | --- | --- |
| `assess` | Reports what blocks the upgrade and what to look out for, and chooses the provider release that takes over each engine. | No |
| `plan` | Writes the v2 objects the upgrade will create to the work directory for review, and pins the v2 charts in `lock.json`. | No |
| `prepare` | Checks that each database has a recent backup, pulls the pinned charts, and exports the v1 state that `switch` carries over and `rollback` restores. | Only the export: nothing v1 runs on |
| `switch` | Removes the v1 control plane, without deleting any database, and installs OpenEverest v2 and the providers. | Yes. No database pod restarts |
| `adopt` | Creates the v2 Instance of each database and hands the Percona cluster over to its provider. | Yes. Each database's pods roll once |
| `finalize` | Deletes what is left of v1: its custom resources and CRDs. | Yes. Can't be undone |

Two more commands go with them:

- `run` runs the phases in order and stops before `finalize`;
- `rollback` restores v1 after `switch`, until the first database is adopted.

`status` shows where an upgrade is, at any time.

### The point of no return

**Rollback to v1 is possible until `adopt` starts adopting the first database.** From any step of `switch`, and after it, `rollback` removes v2 and reinstalls v1 as it was, with every database running. Once adoption of a database has started, `rollback` refuses, and the only way is forward: finish `adopt`.

`adopt` therefore asks for confirmation before it adopts anything (see [Restarts and outages](#restarts-and-outages)), and `status` always says whether rollback is still available.

## Prerequisites

`assess` checks most of these and says what to do about each one. Run it early: it changes nothing.

- **OpenEverest v1 1.17.0 or later**, its Helm release deployed (not in the middle of an install or upgrade).
- **The database operators upgraded.** Each engine runs the same operator minor version in every DB namespace, OLM has finished upgrading it, and that minor version is the one the chosen provider release bundles. `assess` names the version to upgrade to. See [Upgrade OpenEverest operators](https://openeverest.io/docs/1.18/upgrade/upgrade_operators/) in the v1 docs.
- **No pending CR version upgrade** that leaves a database outside the window of that operator. Apply it in v1 first.
- **Every database ready**, not paused, and with no backup, restore or data import in progress.
- **A recent backup of each database**: a successful one newer than 24 hours, by default. `prepare` refuses without it, or takes one with `--take-backups`.
- **cluster-admin access** to the cluster, through a kubeconfig.
- **Network access** from where the tool runs to the Plugin Hub index (`raw.githubusercontent.com`) and to the provider charts (`ghcr.io`), or copies of them passed with `--index` and `--charts`. To learn the version of a PMM server, `assess` also asks the server itself.
- **GitOps paused.** If Argo CD, Flux or Rancher Fleet applies v1's objects, pause it for them first: it would fight the upgrade. `assess` warns about it (`GitOpsManaged`).
- **A maintenance window**: adoption restarts every database once.

Some installations can't be upgraded yet: databases with split-horizon DNS, backups written to Azure Blob Storage, and monitoring by a PMM 2 server. See [Blockers and their workarounds](assess.md#blockers-and-their-workarounds).

## Install the tool

`everest-v1-to-v2` is a single binary for Linux and macOS, on amd64 and arm64. Each OpenEverest v2 release that ships it attaches it to its [GitHub release](https://github.com/openeverest/openeverest/releases), with SHA-256 checksums and a build provenance attestation. The version of the tool is the version of OpenEverest v2 it installs: to upgrade to v2 `2.x.y`, use the tool of release `v2.x.y`.

1. Download the binary for your platform:

    ```sh
    VERSION=v2.x.y   # the OpenEverest v2 release to upgrade to
    OS=linux         # or darwin
    ARCH=amd64       # or arm64
    curl -fsSLO "https://github.com/openeverest/openeverest/releases/download/${VERSION}/everest-v1-to-v2-${OS}-${ARCH}"
    curl -fsSLO "https://github.com/openeverest/openeverest/releases/download/${VERSION}/everest-v1-to-v2-checksums.txt"
    ```

2. Verify it. The release workflow of `openeverest/openeverest` signs a provenance attestation of every binary. Check it with the [GitHub CLI](https://cli.github.com/):

    ```sh
    gh attestation verify "everest-v1-to-v2-${OS}-${ARCH}" \
      --repo openeverest/openeverest \
      --signer-workflow openeverest/openeverest/.github/workflows/release.yml
    ```

    Without access to GitHub's attestation API, download `everest-v1-to-v2-provenance.sigstore.json` from the release too and add `--bundle everest-v1-to-v2-provenance.sigstore.json`. To check only the checksum:

    ```sh
    sha256sum --check --ignore-missing everest-v1-to-v2-checksums.txt   # macOS: shasum -a 256 -c --ignore-missing
    ```

3. Install it:

    ```sh
    chmod +x "everest-v1-to-v2-${OS}-${ARCH}"
    sudo mv "everest-v1-to-v2-${OS}-${ARCH}" /usr/local/bin/everest-v1-to-v2
    ```

    On macOS, a binary downloaded with a browser is quarantined, and Gatekeeper refuses to run it. Remove the quarantine attribute:

    ```sh
    xattr -d com.apple.quarantine /usr/local/bin/everest-v1-to-v2
    ```

4. Check the version, which is also the OpenEverest version it installs:

    ```sh
    everest-v1-to-v2 version
    ```

## Before you start

The tool works on the cluster of the current kubeconfig context, or of `--context`, and on v1 in the namespace `everest-system`, or `--namespace`. It finds the v1 Helm release by itself; pass `--release` if it can't.

Every phase writes its files to a **work directory**, by default `./everest-v1-to-v2-<context>`, after the kubeconfig context (`--workdir` to change it). Run every phase from the same place, or with the same `--workdir`. It holds:

| Path | Content |
| --- | --- |
| `<phase>.json` | The report of each phase: see [Reports](assess.md#reports-and-json-output). |
| `plan/` | The v2 objects the upgrade creates, ready for GitOps, what it does with each database, and `actions.json`, every v1 object `switch` and `finalize` delete or change. |
| `lock.json`, `charts/` | The v2 chart versions and digests the upgrade installs, and the charts themselves. |
| `export/`, `ledger.json` | The export of v1 and the v1 objects the upgrade acts on, by UID. |
| `logs/` | A debug log of each run of a phase. |

:::warning

The work directory and the export hold credentials of v1 and of the databases. Only its owner can read it. Keep it safe, and delete it once you no longer need it.

:::

`prepare` also keeps a copy of the export in Secrets `everest-v1-to-v2-export-*` of the system namespace, so that `rollback` works without the work directory. `finalize` deletes that copy, unless `--keep-export`.

## Upgrade step by step

Running each phase on its own lets you review what the next one does. To run them all at once, see [Run every phase at once](#run-every-phase-at-once).

### 1. Assess

```sh
everest-v1-to-v2 assess
```

`assess` prints a summary of the engines and databases, the provider release it chose for each engine, and every finding with a remedy. Fix the blockers in v1 and run it again until it exits with 0. See [Assess an installation](assess.md).

### 2. Plan

```sh
everest-v1-to-v2 plan
```

`plan` refuses while anything blocks the upgrade. It prints, for each database, how many pods adoption restarts and why, what is dropped or changed in the conversion, and a warning about point-in-time recovery for each database that has it. Review the files in `plan/`: they are the Instances, backup storages and settings v2 will have.

`plan` can run again until `switch` starts. Then the provider releases are frozen until a rollback.

### 3. Prepare

```sh
everest-v1-to-v2 prepare
```

`prepare` checks that the cluster still matches the plan and that each database has a successful backup newer than `--max-backup-age` (24 hours by default). `--take-backups` takes one through v1 for each database that has none, and waits for it, up to `--backup-timeout` (60 minutes). Then it pulls the charts, records the v1 objects, and exports v1. It changes nothing v1 runs on. If you run `plan` again afterwards, run `prepare` again too.

### 4. Switch

```sh
everest-v1-to-v2 switch
```

`switch` prints the cluster, the v1 version, the number of databases and the v2 charts, and asks you to type the name of the kubeconfig context. Then it runs these steps, each recorded in the cluster as it completes:

| # | Step | What it does |
| --- | --- | --- |
| 1 | `snapshot` | Records the pods of the databases. |
| 2 | `freeze-v1` | Deletes v1's admission webhooks, and stops its operator and server. |
| 3 | `owner-audit` | Removes owner references to v1 objects, and relabels backup credentials. |
| 4 | `detach` | Removes v1's finalizers, and those that would delete backup data. |
| 5 | `pin-init-images` | Pins each PXC and PSMDB cluster's init image. |
| 6 | `remove-olm` | Removes the v1 Percona operators. |
| 7 | `apply-crds` | Applies the CRDs of the providers' operators. |
| 8 | `remove-v1-release` | Removes the v1 Helm releases, object by object. |
| 9 | `create-platform` | Hands accounts, the JWT key, settings and the RBAC policy over to v2. |
| 10 | `check-overlap` | Checks that nothing v2 installs exists already. |
| 11 | `install-core` | Installs OpenEverest v2. |
| 12 | `install-providers` | Installs the providers. |
| 13 | `create-storages` | Creates the v2 backup storages and monitoring destinations. |
| 14 | `verify` | Checks that the databases settle under the v2 operators and that no pod restarted. |

Until `remove-v1-release` starts, every run checks again that v1 is what `prepare` recorded, and assesses it again. `switch` installs the charts `prepare` pulled and fetches none.

From `remove-olm` until `install-providers`, no operator manages the databases: nothing handles a failover and no backup runs. The databases keep serving.

After `switch`, the databases run under the v2 operators, but no Instance manages them yet: OpenEverest v2 doesn't list them until `adopt`.

### 5. Adopt

```sh
everest-v1-to-v2 adopt --all
```

Or adopt some databases first, by name:

```sh
everest-v1-to-v2 adopt sales/orders sales/customers
```

Before it changes anything, `adopt` submits every Instance to admission as a dry run, so that a provider refuses a conversion before any database is touched. Then it prints, for each database still on v1, the pods that roll and why, and a line for each database with point-in-time recovery about the recovery gap (see [Backups after the upgrade](backups.md)). It asks you to type the name of the kubeconfig context: once a database is adopted, rollback is no longer available.

For each database, smallest first, it imports v1's backups, creates the Instance, hands the Percona cluster over to it, waits until the Instance is ready, takes a first backup under v2 (PostgreSQL instead waits until its point-in-time recovery window starts), and verifies that the cluster, its volumes and its credentials were kept.

It stops at the first database that fails. `--continue-on-error` goes on with the next one when the failure is safe to re-run, but still stops at a failed verification. `--adopt-timeout` (20 minutes) bounds the wait for each database, and `--backup-timeout` (60 minutes) each backup and import.

### 6. Finalize

```sh
everest-v1-to-v2 finalize
```

`finalize` refuses while a DatabaseCluster has no Instance that controls its cluster and is ready. It then asks you to type the name of the kubeconfig context, deletes v1's custom resources (with orphan propagation, so nothing they own goes with them) and v1's CRDs, checks every database again, and deletes the export the tool kept in the cluster.

- `--drop-unadopted` deletes the DatabaseClusters that have no Instance and leaves their clusters running without OpenEverest.
- `--remove-olm-crds` also deletes OLM's CRDs, when v1 installed OLM and nothing else uses it.
- `--keep-export` keeps the export and the ledger in the cluster.

`finalize` can't be undone. You don't have to run it right away: until you do, v1's custom resources and CRDs stay in the cluster, and nothing acts on them.

## Run every phase at once

```sh
everest-v1-to-v2 run
```

`run` runs `assess`, `plan`, `prepare`, `switch` and `adopt --all` in order, stops at the first phase that fails, and stops before `finalize`, which it prints. `--finalize` runs `finalize` too, and `--until <phase>` stops after that phase, for example `--until plan` to review the plan first. `run` takes every flag of the phases it runs.

It asks you to type the name of the kubeconfig context before `switch`, before the first adoption, and before `finalize`. `--yes` confirms them all. Without a terminal and without `--yes`, `run` refuses to start, unless `--until` stops it before `switch`.

Run again, it resumes: it skips the phases that are done, and doesn't plan again once `prepare` ran.

## Exit codes and re-runs

Every phase exits with one of these:

| Code | Meaning | What to do |
| --- | --- | --- |
| `0` | Done. | Go on with the next phase. |
| `1` | Failed. Running the phase again is safe. | Read the error, fix the cause, and run the same phase again. `status` and the report say what changed. |
| `2` | Blocked, refused or not confirmed, before changing anything. | Fix what it names, or confirm, and run again. |
| `3` | A change was made, then a check of the databases failed. | **Don't run anything again yet.** Look at the database it names first. `status` says what failed. |

Each failure says what failed, whether a database is affected now, whether running again is safe, and the command to run next.

Every phase that changes the cluster records its progress in the cluster as it goes. Run again after an interruption — a crash, a closed laptop, `Ctrl+C` — it resumes where it stopped: `switch` and `rollback` at the step that didn't finish, `adopt` at the database and step it was on. A lock keeps two runs from working on one installation at a time. When the run that holds it is dead, take it over with `--break-lock`.

Phases that change the cluster ask you to type the name of the kubeconfig context before they do. `--yes` confirms without asking; without a terminal to ask on, they refuse unless `--yes` is given.

## Check the progress

```sh
everest-v1-to-v2 status
```

`status` reads the progress the tool keeps in the cluster and changes nothing. It shows the phase and step, the state of each database (`v1`, adopting, adopted and verified, or verification failed), whether rollback to v1 is available, the last failure, and the exact command to run next. For example, during adoption:

```text
Migration 7c1d…  state: adopting  (switch done 14:05 UTC, 2m0s)
Lock      held by host-b/4121/abcd since 17:59 UTC
Databases 3: 1 v1, 1 adopting (db-a/users: wait-ready), 1 adopted+verified
          db-a/users: its Instance isn't ready
          db-a/users: handed over at 2026-12-14T14:10:00Z, and no point in time to recover to until v2's first full backup
Rollback to v1: NOT available (adoption started for db-a/orders, db-a/users)
Next:     everest-v1-to-v2 adopt --all, or everest-v1-to-v2 adopt <namespace>/<name>
```

`status` needs no work directory. `status --json` prints the same as JSON.

## Restarts and outages

| Phase | Database pods |
| --- | --- |
| `assess`, `plan`, `prepare` | Untouched. `prepare --take-backups` takes a backup through v1. |
| `switch` | **No database pod restarts.** The v1 operators go and the v2 operators take over the running clusters. `verify` fails if a pod was replaced or restarted. |
| `adopt` | **Each database rolls once**, as its provider adds its labels and settings to the pods. |
| `finalize` | Untouched. |
| `rollback` | Untouched. Its last step checks that no pod restarted. |

During adoption, the operator restarts the database's pods one at a time:

- **A database with more than one replica stays available.** Connections to the pod that restarts drop and must reconnect, and a primary can move to another member.
- **A database with a single replica is unavailable while its pod restarts.** The tests observed 15 to 55 seconds. `plan` and the `adopt` confirmation mark these databases: `single replica: brief outage`.

What rolls, and why, depends on the engine and the provider release, for example new pod labels, PostgreSQL resource requests set from the limits ([provider-percona-postgresql#150](https://github.com/openeverest/provider-percona-postgresql/issues/150)) or a new pgBackRest image ([provider-percona-postgresql#151](https://github.com/openeverest/provider-percona-postgresql/issues/151)). `plan` prints it per database, and `adopt` again before you confirm:

```text
DATABASE      ENGINE  REPLICAS  PODS THAT ROLL  WHY
sales/orders  pxc     3         5               pod labels change
dev/scratch   psmdb   1         1               pod labels change; single replica: brief outage
```

Adopt databases one by one, at a time that suits each, with `adopt <namespace>/<name>`.

If a database pod restarts during `switch` for a reason of its own, such as an OOM kill or a node drain, `verify` fails. Once you have checked the cause, accept the pod by its exact name with `--accept-restarts=<namespace>/<pod>` and run `switch` again.

After adoption, an Instance can list pending maintenance, such as raising the operator CR version. It follows the Instance's maintenance settings, and restarts pods when it is applied: approve it in a maintenance window. See [Known issues](#known-issues) before you raise the CR version of a MongoDB database.

## Roll back

```sh
everest-v1-to-v2 rollback
```

`rollback` undoes `switch`, from any of its steps, until the first adoption. It deletes the v2 objects the upgrade created, uninstalls the providers and OpenEverest v2, restores v1's accounts, settings and RBAC policy, the owner references and finalizers `switch` removed and the init images it pinned, reinstalls the v1 Helm releases as they were, has OLM install v1's operators at the versions v1 ran, and checks that every database is ready under v1 with no pod restarted. The databases keep running throughout.

It reads the export from the cluster, so it doesn't need the work directory; when the work directory has one too, the two must match. Like `switch`, it asks for confirmation, records its progress, and resumes when run again. `--ready-timeout` (15 minutes) bounds the wait for v1 and the databases, and `--install-timeout` (10 minutes) each Helm uninstall and install.

Once rollback is done, start again with `prepare`. It leaves the Percona CRDs in place (OLM put them back at v1's versions) and the work directory's copy of the export, which holds v1's credentials: delete it when you no longer need it.

`rollback` refuses once adoption of a database has started, and says which databases and at which step. Then finish the adoption with `adopt`.

## After the upgrade

- Log in to OpenEverest v2 with your v1 accounts: `switch` carries over the accounts, the JWT key, the settings and the RBAC policy. Check that the instances are **Ready**.
- Check backups: [Backups after the upgrade](backups.md). Keep v1's backups until v1's retention would have expired them.
- Replace v1's objects in Git with the v2 objects in `plan/` before you resume GitOps.
- Run `finalize` once every database is adopted and checked.

## Global flags

| Flag | Default | Description |
| --- | --- | --- |
| `--kubeconfig` | `$KUBECONFIG`, or `~/.kube/config` | Path to the kubeconfig file. |
| `--context` | The current context | Kubeconfig context to use. |
| `--namespace` | `everest-system` | Namespace OpenEverest v1 is installed in. |
| `--release` | Found | Name of the v1 Helm release, by default the release of chart `openeverest` 1.x in `--namespace`. |
| `--workdir` | `./everest-v1-to-v2-<context>` | Work directory. |
| `--ignore-blocker` | | Proceed despite the blocker of this code, if it may be ignored. Repeat for several. See [Ignoring a blocker](assess.md#ignoring-a-blocker). |
| `--json` | | Print the phase's result as JSON on stdout, and the progress on stderr. |
| `--yes`, `-y` | | Confirm without typing the context name. Phases that change the cluster only. |
| `--break-lock` | | Take the lock over from another run that is dead. Phases that change the cluster only. |

Run `everest-v1-to-v2 <phase> --help` for the flags of each phase.

## Known issues

These are open at the time of writing. They are tracked under [openeverest/openeverest#3905](https://github.com/openeverest/openeverest/issues/3905) and in the providers' repositories.

**Adoption**

- PostgreSQL: adoption with provider-percona-postgresql 0.8.0 creates a schema named `postgres` in each database, which comes before `public` in the `postgres` user's search path ([provider-percona-postgresql#152](https://github.com/openeverest/provider-percona-postgresql/issues/152)). The tool doesn't choose 0.8.0 by itself. See [PostgreSQL provider release](assess.md#postgresql-provider-release).
- PostgreSQL: adoption sets resource requests from the limits ([#150](https://github.com/openeverest/provider-percona-postgresql/issues/150)) and replaces the pgBackRest image ([#151](https://github.com/openeverest/provider-percona-postgresql/issues/151)), which roll every pod.
- MongoDB: an Instance without monitoring leaves PMM enabled with no image on a cluster it adopts ([provider-percona-server-mongodb#205](https://github.com/openeverest/provider-percona-server-mongodb/issues/205)). The tool turns PMM off in the handover.
- PXC: for about two minutes after the handover the Instance reads `EngineError` while the binlog collector rolls ([provider-percona-xtradb-cluster#98](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/98)). `adopt` waits it out.
- PXC: now and then, the binlog collector crash-loops after it restarts, and the Instance stays not ready ([provider-percona-xtradb-cluster#100](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/100)).

**After adoption**

- MongoDB: raising the CR version to 1.24 takes down a cluster with backups and user-provided certificates only ([provider-percona-server-mongodb#204](https://github.com/openeverest/provider-percona-server-mongodb/issues/204)). Don't approve that maintenance on such a cluster until it is fixed.
- PXC and MongoDB: raising the CR version must drop the init image `switch` pinned ([provider-percona-xtradb-cluster#95](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/95), [provider-percona-server-mongodb#203](https://github.com/openeverest/provider-percona-server-mongodb/issues/203)). `adopt` checks that the pin is gone.
- PXC: uninstalling the provider leaves the operator's validating webhook, which blocks every PXC write ([provider-percona-xtradb-cluster#96](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/96)).
- PostgreSQL: the operator's `archive_command` reports success when pgBackRest fails to archive a WAL segment, so that segment is lost to point-in-time recovery without an error ([provider-percona-postgresql#156](https://github.com/openeverest/provider-percona-postgresql/issues/156)). This affects v1 as well as v2.
- PostgreSQL: "cannot change immutable backup spec" is logged on every Backup reconcile ([provider-percona-postgresql#154](https://github.com/openeverest/provider-percona-postgresql/issues/154)).

**Backups and restores** — see [Backups after the upgrade](backups.md) for what to do:

- No point-in-time recovery to before the handover ([openeverest/openeverest#3904](https://github.com/openeverest/openeverest/issues/3904)), and v1's own logs end up to some minutes before it, as nothing flushes them first ([openeverest/openeverest#4021](https://github.com/openeverest/openeverest/issues/4021)).
- MongoDB and PXC: a restore to a point in time between the handover and v2's first backup is accepted and never ends ([provider-percona-server-mongodb#206](https://github.com/openeverest/provider-percona-server-mongodb/issues/206), [provider-percona-xtradb-cluster#99](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/99)).
- PostgreSQL: restoring an imported v1 backup into the same Instance hangs ([provider-percona-postgresql#153](https://github.com/openeverest/provider-percona-postgresql/issues/153)).
- PXC: a restore runs out of memory when the buffer pool exceeds the memory limit, and leaves the cluster paused ([provider-percona-xtradb-cluster#97](https://github.com/openeverest/provider-percona-xtradb-cluster/issues/97)).
- MongoDB: after a point-in-time restore, a restore from an imported v1 backup fails with "get backup meta: not found" ([provider-percona-server-mongodb#207](https://github.com/openeverest/provider-percona-server-mongodb/issues/207)).
- A backup import can list an Instance's own backups a second time ([openeverest/openeverest#4005](https://github.com/openeverest/openeverest/issues/4005)). The tool deletes the duplicates its imports make.

**Monitoring**

- No release of monitoring-pmm can take PMM monitoring over yet ([monitoring-pmm#27](https://github.com/openeverest/monitoring-pmm/issues/27)). Until one can, monitored databases block with `NoMonitoringRelease`. See [Monitoring](assess.md#monitoring).
