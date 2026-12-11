# EventGroup hierarchies

An `EventGroup` belongs to an `EventGroupHierarchy` when its
`entity_key.entity_type` matches the `entity_type` of a level defined by its
`DataProvider`. The `EventGroup` is at that level. Members with valid
`entity_path` values form trees scoped to a `DataProvider` and a
`MeasurementConsumer`. A tree's root is at the least granular level. Each
`EventGroup` in a tree roots a subtree consisting of itself and its
descendants.

## EventGroups created before a hierarchy applies

When an `EventGroup` predates the inclusion of its entity type in a hierarchy,
the server derives its `entity_path` from the configured metadata ID keys if
they form a valid path. The `parent_event_group_in` and
`entity_path_starts_with` filters on `ListEventGroups` use the derived path and
exclude resources without a valid path.

## Updating hierarchy metadata

The `entity_metadata_keys` of an `EventGroupHierarchy.Level` identify the keys
owned by that level. The values an `EventGroup` at the owning level supplies
for those keys in `entity_metadata` are canonical within its subtree.

`effective_entity_metadata` starts with the `EventGroup`'s local metadata.
Values present in a non-deleted ancestor's `entity_metadata` take precedence
for keys owned by that ancestor's level. If the owning ancestor is missing,
deleted, or omits the key, the local value is used when present.

To change a canonical value for a subtree, use `UpdateEventGroup` to update
the key on the `EventGroup` at the owning level.
