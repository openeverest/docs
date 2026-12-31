import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# Upgrade from OpenEverest v1

The `openeverest-v1-to-v2` tool upgrades an OpenEverest v1 installation to v2 in place. Your databases keep running and keep their data: the tool replaces v1's control plane with v2, then hands each database over to v2. To move databases to another cluster instead, use the [Migrations plugin](https://github.com/openeverest/plugin-migrations).

You must be on OpenEverest v1 1.17.0 or later.

## What to know first

- Each database restarts once, when v2 adopts it. A database with a single replica is unavailable while it restarts, typically for 15 to 55 seconds.
- Between removing v1's operators and starting v2's, a few minutes, no operator manages the databases: they keep serving, but nothing handles a failover or takes a backup.
- v2 can't recover a database to a point in time before its adoption, nor until its first backup under v2. See [Backups after the upgrade](backups.md).
- Some databases can't be upgraded as they are: those that back up to Azure Blob Storage, MongoDB and PostgreSQL databases that back up to Google Cloud Storage, those monitored by PMM 2, and those with split-horizon DNS. `assess` finds them, and [Blockers and their workarounds](assess.md#blockers-and-their-workarounds) says what to do.
- Rehearse the upgrade on a copy of your installation before you upgrade production.

## Before you begin

- [ ] Each database has a successful backup newer than 24 hours.
- [ ] Your kubeconfig points at the v1 cluster, with cluster-admin access.
- [ ] Argo CD, Flux or Fleet, if they manage OpenEverest's objects, are paused.
- [ ] You have a maintenance window.
- [ ] The machine you run the tool on can reach `github.com`, `raw.githubusercontent.com` and `ghcr.io`.
- [ ] You have rehearsed the upgrade on a copy of your installation.

`assess`, in step 2, checks the rest. For the full list, see [Requirements](how_it_works.md#requirements).

## Upgrade

### Step 1. Install the tool

Download the tool of the OpenEverest v2 release you upgrade to. Replace `v2.x.y` with that release.

<Tabs>
<TabItem value="linux" label="Linux">

```sh
curl -fsSL -o openeverest-v1-to-v2 \
  https://github.com/openeverest/openeverest/releases/download/v2.x.y/openeverest-v1-to-v2-linux-amd64
chmod +x openeverest-v1-to-v2
sudo mv openeverest-v1-to-v2 /usr/local/bin/
```

On ARM, download `openeverest-v1-to-v2-linux-arm64` instead.

</TabItem>
<TabItem value="macos" label="macOS">

```sh
curl -fsSL -o openeverest-v1-to-v2 \
  https://github.com/openeverest/openeverest/releases/download/v2.x.y/openeverest-v1-to-v2-darwin-arm64
chmod +x openeverest-v1-to-v2
sudo mv openeverest-v1-to-v2 /usr/local/bin/
```

On an Intel Mac, download `openeverest-v1-to-v2-darwin-amd64` instead. If you downloaded the file with a browser, remove its quarantine: `xattr -d com.apple.quarantine /usr/local/bin/openeverest-v1-to-v2`.

</TabItem>
</Tabs>

Optional: [verify the download](how_it_works.md#install-and-verify-the-tool) with its attestation.

### Step 2. Check that you can upgrade

```sh
openeverest-v1-to-v2 assess
```

When nothing blocks the upgrade, the report's last line starts with:

```text
Result: nothing blocks the upgrade
```

If it ends with `Result: the upgrade is blocked`, fix each blocker in v1 as its `Remedy:` line says, and run `assess` again. [Assess an installation](assess.md) explains each blocker.

If you pin a provider release with `--provider`, pass the same flag to `plan` in the next step.

### Step 3. Review what will happen

```sh
openeverest-v1-to-v2 plan
```

`plan` changes nothing. It lists, for each database, how many pods restart when v2 adopts it and why, and what the upgrade changes in its settings. It writes the v2 objects the upgrade creates to the work directory, `./openeverest-v1-to-v2-<context>`, for you to review.

### Step 4. Switch the control plane

1. Export v1's state and check that each database has a recent backup:

    ```sh
    openeverest-v1-to-v2 prepare
    ```

    If it refuses because a database has no recent backup, run `openeverest-v1-to-v2 prepare --take-backups` to take one.

2. Replace v1's control plane with v2:

    ```sh
    openeverest-v1-to-v2 switch
    ```

3. At the prompt `Type "<context>" to continue:`, type the name of your kubeconfig context.

    `switch` takes a few minutes. The databases keep running, and none of their pods restarts.

4. Check the result:

    ```sh
    openeverest-v1-to-v2 status
    ```

    `Rollback to v1:` reads `available`, and `Next:` names `adopt`.

5. Open the OpenEverest UI at the same address as v1, and log in with your v1 account. Check that your applications still reach their databases.

    The UI doesn't list the databases yet: v2 adopts them in the next steps.

Not happy? `openeverest-v1-to-v2 rollback` brings v1 back as it was.

### Step 5. Adopt one database first

Choose a small or non-critical database, and adopt it alone:

```sh
openeverest-v1-to-v2 adopt <namespace>/<name>
```

`adopt` lists the pods that restart in the database, and asks you to type the name of your kubeconfig context.

:::danger[Point of no return]

Once a database is adopted, you can't roll back to v1.

:::

When `adopt` exits with 0, check that the database's Instance reads `Ready` and that its applications connect:

```sh
kubectl get instance <name> -n <namespace>
```

### Step 6. Adopt the rest

```sh
openeverest-v1-to-v2 adopt --all
```

At the prompt, type the name of your kubeconfig context. `adopt` adopts the databases one at a time, and stops at the first that fails.

### Step 7. Optional: finalize

Once every database has run well under v2 for a while, remove what is left of v1:

```sh
openeverest-v1-to-v2 finalize
```

At the prompt, type the name of your kubeconfig context.

:::danger[Can't be undone]

`finalize` deletes v1's custom resources and CRDs for good. Until you run it, they stay in the cluster, and nothing acts on them.

:::

When it's done, delete the work directory: it holds v1's credentials.

## You're done when

- `openeverest-v1-to-v2 status` lists every database as `adopted+verified`.
- The OpenEverest v2 UI lists every database as **Ready**, and you log in with your v1 accounts.
- Each database has a backup taken under v2. See [Backups after the upgrade](backups.md).

:::tip[Shortcut]

`openeverest-v1-to-v2 run` runs steps 2 to 6 in one go, and asks you to confirm before the switch and before the first adoption. See [Run every phase at once](how_it_works.md#run-every-phase-at-once).

:::

## If something goes wrong

- **A command failed or was interrupted**: run the same command again. It resumes where it stopped.
- **It exited with 2**: nothing changed. Fix what it reports, and run it again.
- **It exited with 3**: a database failed a check after a change. Don't run anything again before you look at it.

See [Troubleshooting](troubleshooting.md) for each failure and how to roll back.

## What's next

- [Backups after the upgrade](backups.md): what to restore from, and v1's backups.
- [Known issues](known_issues.md) of the tool and the providers.
- [How it works](how_it_works.md): every phase, what restarts, and the flags.
- If you use GitOps, replace v1's objects in Git with the v2 objects in the work directory's `plan/` folder, then resume it.
