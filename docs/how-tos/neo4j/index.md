# Neo4j how-tos

These guides cover Neo4j-specific topology, licensing, TLS, and graph workflows
in OpenEverest. The shared `Instance` and connection-Secret contracts remain
provider-independent; edition, component types, version bundles, and topology
parameters come from the installed provider.

Start with Community `standalone` for a single graph server. Neo4j `cluster`
requires Enterprise and explicit license acceptance, and should be used only
when the deployment needs its primary, analytics, or read pools.

The current examples use the Neo4j Kubernetes Operator provider published in
the Plugin Hub. Check the selected provider's current compatibility and
licensing terms before deployment.

## Start here

- [Create a Neo4j Community instance](create-community-instance.md)
