# ClickHouse how-tos

These guides cover ClickHouse-specific topology, storage, and query workflows
in OpenEverest. The shared `Instance` and connection-Secret contracts remain
provider-independent; component names, topology parameters, versions, and
backup behavior come from the installed provider.

Use the `standalone` topology for a first deployment, development, or a workload
that does not require replicated shards. Use the `replicated` topology when you
need replica placement and a ClickHouse Keeper quorum.

The current examples use the Altinity ClickHouse provider published in the
Plugin Hub. Check the selected provider's supported versions, compatibility,
and backup capabilities before deployment.

## Start here

- [Create a standalone ClickHouse instance](create-standalone-instance.md)
