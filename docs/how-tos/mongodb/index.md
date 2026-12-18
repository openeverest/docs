# MongoDB how-tos

These guides cover MongoDB-specific topology, connection, and operation choices
in OpenEverest. The shared `Instance` workflow stays provider-independent, while
provider names, component types, version bundles, and topology parameters come
from the installed provider.

Start with a replica set for a highly available MongoDB deployment that does not
need horizontal partitioning. Move to a sharded topology when data size, write
volume, or placement requirements justify the additional config-server,
router, and shard components.

The current examples use the Percona Server for MongoDB provider published in
the Plugin Hub. Check the provider's capabilities and compatibility before
selecting an alternative implementation.

## Start here

- [Create a MongoDB replica set](create-replica-set-instance.md)
