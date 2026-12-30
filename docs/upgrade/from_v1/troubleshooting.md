# Troubleshooting the upgrade from v1

Every failure of `openeverest-v1-to-v2` says what failed, whether a database is affected now, whether running again is safe, and the command to run next. `openeverest-v1-to-v2 status` shows the same at any time, and the debug log of each run is in the work directory's `logs/`.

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

`switch`, `adopt`, `finalize`, `rollback` and `run` ask you to type the name of the kubeconfig context before they change anything. `--yes` confirms without asking; without a terminal to ask on, they refuse unless `--yes` is given.

## Common failures

**`assess`, `plan` or `prepare` exits with 2.** Something blocks the upgrade, and nothing changed. Fix each blocker as its remedy says, and run the phase again. See [Assess an installation](assess.md#blockers-and-their-workarounds).

**`prepare` refuses with `NoRecentBackup`.** A database has no successful backup newer than `--max-backup-age` (24 hours). Run `openeverest-v1-to-v2 prepare --take-backups`, or take a backup in v1. A database without a backup storage can't have one taken: `--ignore-blocker=NoRecentBackup` upgrades it without one.

**`plan` refuses after `switch` started.** The provider releases are frozen once `switch` starts. Finish the upgrade with the plan you have, or roll back first.

**Another run holds the lock.** Only one run works on an installation at a time. If the other run is dead, for example its laptop is gone, take the lock over with `--break-lock`.

**`switch` waits for a v1 operator pod that doesn't stop.** A pod OLM deleted can keep running until the kubelet kills it, after a grace period of up to 10 minutes. When the pod still runs 30 seconds after its deletion and uses a bound service account token, `switch` deletes its object at once and records a note about it, which `status` shows: the token is then rejected, so the operator can't act. With a legacy service account token, `switch` refuses instead and says when the kubelet kills the pod. Run `switch` again after that time. If the pod still runs then, restart the kubelet on its node, or drain the node.

**`switch` fails at `verify` because a database pod restarted.** `switch` restarts no database pod, so `verify` fails on any restart. If a pod restarted for a reason of its own, such as an OOM kill or a node drain, check the cause, then accept the pod by its exact name and run `switch` again:

```sh
openeverest-v1-to-v2 switch --accept-restarts=<namespace>/<pod>
```

**`adopt` refuses a database before it changes anything.** `adopt` submits every Instance to admission as a dry run first, and exits with 2 listing each refusal. Nothing changed: fix what the provider refuses, and run `adopt` again.

**`adopt` says a provider isn't ready.** Right after `switch` or a rollback, a provider's admission webhook may not answer yet. `adopt` tries again for up to 3 minutes. Check the provider's pods in the namespace of v1, then run `adopt` again.

**`adopt` waits for "a restorable time" of a PostgreSQL database.** After the handover, `adopt` waits until point-in-time recovery of the database is available under v2. The operator reports it only once a transaction commits after v2's first full backup, so an idle database keeps `adopt` waiting, up to `--backup-timeout`. Write to the database, for example with an application or by inserting a row, and `adopt` goes on within a minute or two.

**`adopt` exits with 3.** A database failed its verification after the handover: its cluster, a volume, a credential, or the init image pin isn't as it must be. Don't run anything again. Look at the database `status` names, then run `openeverest-v1-to-v2 adopt <namespace>/<name>` to check it again.

**`finalize` refuses.** A DatabaseCluster has no Instance that controls its cluster and is ready. Adopt it, or, to leave it running without OpenEverest, pass `--drop-unadopted`.

**`rollback` refuses.** A database has an Instance already: the upgrade is past the point of no return. `rollback` names each database and its step. Finish the adoption with `adopt`.

## Roll back

```sh
openeverest-v1-to-v2 rollback
```

`rollback` undoes `switch`, from any of its steps, until `adopt` creates the first Instance. It deletes the v2 objects the upgrade created, uninstalls the providers and OpenEverest v2, restores v1's accounts, settings and RBAC policy, the owner references and finalizers `switch` removed and the init images it pinned, reinstalls the v1 Helm releases as they were, has OLM install v1's operators at the versions v1 ran, and checks that every database is ready under v1 with no pod restarted. The databases keep running throughout.

It reads the export from the cluster, so it doesn't need the work directory; when the work directory has one too, the two must match. Like `switch`, it asks for confirmation, records its progress, and resumes when run again. `--ready-timeout` (15 minutes) bounds the wait for v1 and the databases, and `--install-timeout` (10 minutes) each Helm uninstall and install.

Once rollback is done, start again with `prepare`. It leaves the Percona CRDs in place (OLM put them back at v1's versions) and the work directory's copy of the export, which holds v1's credentials: delete it when you no longer need it.

`rollback` refuses once adoption of a database has started, and says which databases and at which step. Then finish the adoption with `adopt`.

## Get help

If a failure isn't covered here, look for it in [Known issues](known_issues.md), then [ask for help](../../get-help.md) with the phase's report (`<phase>.json`) and its debug log from the work directory. They hold names from your installation: check them before you share them.
