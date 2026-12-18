# MySQL how-tos

These guides cover MySQL-specific choices and operations in OpenEverest. The
shared `Instance` workflow remains the same for every provider: install a
provider, create an `Instance`, wait for it to become Ready, and use the
generated connection Secret.

MySQL providers can expose different replication models, versions, proxies,
backup capabilities, and Kubernetes compatibility. Check the provider's
Plugin Hub page and release notes before selecting it.

The current examples use the Percona Server for MySQL provider because it is the
published MySQL provider in the Plugin Hub. Its MySQL Group Replication topology
provides a multi-primary-capable cluster with automatic group membership, while
its async topology uses an orchestrator for failover. Choose the topology for
your consistency and failure-handling requirements.

## Start here

- [Create a MySQL Group Replication instance](create-group-replication-instance.md)
