# Updating hierarchy metadata

Create EventGroups from the root down. For a type covered by an
`EventGroupHierarchy`, supply the full `entity_path` and the metadata ID keys
for every entry. A non-root EventGroup requires a live parent. The path is
immutable. For EventGroups that predate the hierarchy, the server derives the
path from their configured metadata ID keys when those keys form a valid path.
The hierarchy filters use the path and parent returned by the API.

To rename a brand, update its owned `brand_name` on the brand EventGroup with
`UpdateEventGroup` or `BatchUpdateEventGroups`. Descendants read the brand's
value in `entity_metadata`. A child's stored `brand_name` is a fallback for
reads when the owning ancestor is absent or deleted.

Delete EventGroups from the leaves up. Deleting an EventGroup with live
children returns `FAILED_PRECONDITION`.
