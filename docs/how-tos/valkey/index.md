# Valkey how-tos

These guides cover Valkey-specific topology, TLS, persistence, and connection
workflows in OpenEverest. The shared `Instance` and connection-Secret contracts
remain provider-independent, while provider names, component types, version
bundles, and topology parameters come from the installed provider.

Use the `replication` topology for one shard with a primary and read replicas.
Use the `cluster` topology only when the workload needs horizontal
partitioning across at least three shards and your clients are cluster-aware.

The current examples use the community Valkey Operator provider published in
the Plugin Hub. Check the provider's TLS, backup, and Kubernetes compatibility
before deployment.

## Start here

- [Create a replicated Valkey instance](create-replication-instance.md)
