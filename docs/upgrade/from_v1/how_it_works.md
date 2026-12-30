# How the upgrade from v1 works

This page is the reference for `openeverest-v1-to-v2`. To upgrade, follow [Upgrade from OpenEverest v1](upgrade_from_v1.md).

## The phases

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

Once a database is adopted, you can't roll back to v1.

From any step of `switch`, and after it, `rollback` removes v2 and reinstalls v1 as it was, with every database running, until `adopt` creates the first Instance. An `adopt` interrupted before that, for example while it converts v1's backups, can still be rolled back. Once an Instance exists, `rollback` refuses, and the only way is forward: finish `adopt`.

`adopt` therefore asks for confirmation before it adopts anything (see [Restarts and outages](#restarts-and-outages)), and `status` always says whether rollback is still available.

## Requirements

`assess` checks most of these and says what to do about each one. Run it early: it changes nothing.

- **OpenEverest v1 1.17.0 or later**, its Helm release deployed (not in the middle of an install or upgrade).
- **The database operators upgraded.** Each engine runs the same operator minor version in every DB namespace, OLM has finished upgrading it, and that minor version is the one the chosen provider release bundles. `assess` names the version to upgrade to. See [Upgrade OpenEverest operators](https://openeverest.io/docs/1.18/upgrade/upgrade_operators/) in the v1 docs.
- **No pending CR version upgrade** that leaves a database outside the window of that operator. Apply it in v1 first.
- **Every database ready**, not paused, and with no backup, restore or data import in progress.
- **A recent backup of each database**: a successful one newer than 24 hours, by default. `prepare` refuses without it, or takes one with `--take-backups`.
- **cluster-admin access** to the cluster, through a kubeconfig.
- **Network access** from where the tool runs to the Plugin Hub index (`raw.githubusercontent.com`) and the OpenEverest and provider charts (`ghcr.io`), or copies of the index and the provider charts passed with `--index` and `--charts`. To learn the version of a PMM server, `assess` also asks the server itself.
- **GitOps paused.** If Argo CD, Flux or Rancher Fleet applies v1's objects, pause it for them first: it would fight the upgrade. `assess` warns about it (`GitOpsManaged`).
- **A maintenance window**: adoption restarts every database once.

Some installations can't be upgraded yet: databases with split-horizon DNS, backups written to Azure Blob Storage, and monitoring by a PMM 2 server. See [Blockers and their workarounds](assess.md#blockers-and-their-workarounds).

## Install and verify the tool

`openeverest-v1-to-v2` is a single binary for Linux and macOS, on amd64 and arm64. Each OpenEverest v2 release that ships it attaches it to its [GitHub release](https://github.com/openeverest/openeverest/releases), with SHA-256 checksums and a build provenance attestation. The version of the tool is the version of OpenEverest v2 it installs: to upgrade to v2 `2.x.y`, use the tool of release `v2.x.y`.

1. Download the binary for your platform:

    ```sh
    VERSION=v2.x.y   # the OpenEverest v2 release to upgrade to
    OS=linux         # or darwin
    ARCH=amd64       # or arm64
    curl -fsSLO "https://github.com/openeverest/openeverest/releases/download/${VERSION}/openeverest-v1-to-v2-${OS}-${ARCH}"
    curl -fsSLO "https://github.com/openeverest/openeverest/releases/download/${VERSION}/openeverest-v1-to-v2-checksums.txt"
    ```

2. Verify it. The release workflow of `openeverest/openeverest` signs a provenance attestation of every binary. Check it with the [GitHub CLI](https://cli.github.com/):

    ```sh
    gh attestation verify "openeverest-v1-to-v2-${OS}-${ARCH}" \
      --repo openeverest/openeverest \
      --signer-workflow openeverest/openeverest/.github/workflows/release.yml
    ```

    Without access to GitHub's attestation API, download `openeverest-v1-to-v2-provenance.sigstore.json` from the release too and add `--bundle openeverest-v1-to-v2-provenance.sigstore.json`. To check only the checksum:

    ```sh
    sha256sum --check --ignore-missing openeverest-v1-to-v2-checksums.txt   # macOS: shasum -a 256 -c --ignore-missing
    ```

3. Install it:

    ```sh
    chmod +x "openeverest-v1-to-v2-${OS}-${ARCH}"
    sudo mv "openeverest-v1-to-v2-${OS}-${ARCH}" /usr/local/bin/openeverest-v1-to-v2
    ```

    On macOS, a binary downloaded with a browser is quarantined, and Gatekeeper refuses to run it. Remove the quarantine attribute:

    ```sh
    xattr -d com.apple.quarantine /usr/local/bin/openeverest-v1-to-v2
    ```

4. Check the version, which is also the OpenEverest version it installs:

    ```sh
    openeverest-v1-to-v2 version
    ```

## The work directory

The tool works on the cluster of the current kubeconfig context, or of `--context`, and on v1 in the namespace `everest-system`, or `--namespace`. It finds the v1 Helm release by itself; pass `--release` if it can't.

Every phase writes its files to a **work directory**, by default `./openeverest-v1-to-v2-<context>`, after the kubeconfig context (`--workdir` to change it). Run every phase from the same place, or with the same `--workdir`. It holds:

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

`prepare` also keeps a copy of the export in Secrets `openeverest-v1-to-v2-export-*` of the system namespace, so that `rollback` works without the work directory. `finalize` deletes that copy, unless `--keep-export`.

## Each phase in detail

[Upgrade from OpenEverest v1](upgrade_from_v1.md) runs each phase on its own. This section says what each one does, and its flags. To run them all at once, see [Run every phase at once](#run-every-phase-at-once).

### assess

```sh
openeverest-v1-to-v2 assess
```

`assess` prints a summary of the engines and databases, the provider release it chose for each engine, and every finding with a remedy. Fix the blockers in v1 and run it again until it exits with 0. See [Assess an installation](assess.md).

### plan

```sh
openeverest-v1-to-v2 plan
```

`plan` refuses while anything blocks the upgrade. It prints, for each database, how many pods adoption restarts and why, what is dropped or changed in the conversion, and a warning about point-in-time recovery for each database that has it. Review the files in `plan/`: they are the Instances, backup storages and settings v2 will have.

`plan` can run again until `switch` starts. Then the provider releases are frozen until a rollback.

### prepare

```sh
openeverest-v1-to-v2 prepare
```

`prepare` checks that the cluster still matches the plan and that each database has a successful backup newer than `--max-backup-age` (24 hours by default). `--take-backups` takes one through v1 for each database that has none, and waits for it, up to `--backup-timeout` (60 minutes). Then it pulls the charts, records the v1 objects, and exports v1. It changes nothing v1 runs on. If you run `plan` again afterwards, run `prepare` again too.

### switch

```sh
openeverest-v1-to-v2 switch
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

### adopt

```sh
openeverest-v1-to-v2 adopt --all
```

Or adopt some databases first, by name:

```sh
openeverest-v1-to-v2 adopt sales/orders sales/customers
```

Before it changes anything, `adopt` submits every Instance to admission as a dry run, so that a provider refuses a conversion before any database is touched. Then it prints, for each database still on v1, the pods that roll and why, and a line for each database with point-in-time recovery about the recovery gap (see [Backups after the upgrade](backups.md)). It asks you to type the name of the kubeconfig context: once a database is adopted, rollback is no longer available.

For each database, smallest first, it converts v1's backups, creates the Instance, hands the Percona cluster over to it, waits until the Instance is ready, takes a first backup under v2 (PostgreSQL instead waits until its point-in-time recovery window starts), and verifies that the cluster, its volumes and its credentials were kept.

If a provider's admission webhook doesn't answer yet, as right after `switch` or a rollback, `adopt` tries again every 2 seconds for up to 3 minutes, then fails saying the provider isn't ready.

It stops at the first database that fails. `--continue-on-error` goes on with the next one when the failure is safe to re-run, but still stops at a failed verification. `--adopt-timeout` (20 minutes) bounds the wait for each database, and `--backup-timeout` (60 minutes) each backup and each converted v1 backup.

### finalize

```sh
openeverest-v1-to-v2 finalize
```

`finalize` refuses while a DatabaseCluster has no Instance that controls its cluster and is ready. It then asks you to type the name of the kubeconfig context, deletes v1's custom resources (with orphan propagation, so nothing they own goes with them) and v1's CRDs, checks every database again, and deletes the export the tool kept in the cluster.

- `--drop-unadopted` deletes the DatabaseClusters that have no Instance and leaves their clusters running without OpenEverest.
- `--remove-olm-crds` also deletes OLM's CRDs, when v1 installed OLM and nothing else uses it.
- `--keep-export` keeps the export and the ledger in the cluster.

`finalize` can't be undone. You don't have to run it right away: until you do, v1's custom resources and CRDs stay in the cluster, and nothing acts on them.

## Run every phase at once

```sh
openeverest-v1-to-v2 run
```

`run` runs `assess`, `plan`, `prepare`, `switch` and `adopt --all` in order, stops at the first phase that fails, and stops before `finalize`, which it prints. `--finalize` runs `finalize` too, and `--until <phase>` stops after that phase, for example `--until plan` to review the plan first. `run` takes every flag of the phases it runs.

It asks you to type the name of the kubeconfig context before `switch`, before the first adoption, and before `finalize`. `--yes` confirms them all. Without a terminal and without `--yes`, `run` refuses to start, unless `--until` stops it before `switch`.

Run again, it resumes: it skips the phases that are done, and doesn't plan again once `prepare` ran.

## Check the progress

```sh
openeverest-v1-to-v2 status
```

`status` reads the progress the tool keeps in the cluster and changes nothing. It shows the phase and step, the state of each database (`v1`, adopting, adopted and verified, or verification failed), whether rollback to v1 is available, the last failure, and the exact command to run next. For example, during adoption:

```text
Migration 7c1d…  state: adopting  (switch done 14:05 UTC, 2m0s)
Lock      held by host-b/4121/abcd since 17:59 UTC
Databases 3: 1 v1, 1 adopting (db-a/users: wait-ready), 1 adopted+verified
          db-a/users: its Instance isn't ready
          db-a/users: handed over at 2026-12-14T14:10:00Z, and no point in time to recover to until v2's first full backup
Rollback to v1: NOT available (adoption started for db-a/orders, db-a/users)
Next:     openeverest-v1-to-v2 adopt --all, or openeverest-v1-to-v2 adopt <namespace>/<name>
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

After adoption, an Instance can list pending maintenance, such as raising the operator CR version. It follows the Instance's maintenance settings, and restarts pods when it is applied: approve it in a maintenance window. See [Known issues](known_issues.md) before you raise the CR version of a MongoDB database.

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
| `--workdir` | `./openeverest-v1-to-v2-<context>` | Work directory. |
| `--ignore-blocker` | | Proceed despite the blocker of this code, if it may be ignored. Repeat for several. See [Ignoring a blocker](assess.md#ignoring-a-blocker). |
| `--json` | | Print the phase's result as JSON on stdout, and the progress on stderr. |
| `--yes`, `-y` | | Confirm without typing the context name. Phases that change the cluster only. |
| `--break-lock` | | Take the lock over from another run that is dead. Phases that change the cluster only. |

Run `openeverest-v1-to-v2 <phase> --help` for the flags of each phase.
