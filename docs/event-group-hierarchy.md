# Updating hierarchy metadata

For an EventGroup that predates its hierarchy, the server derives `entity_path`
from its configured metadata ID keys when they form a valid path. The
`parent_event_group_in` and `entity_path_starts_with` filters use the derived
path and exclude EventGroups without a valid path.

Suppose the brand level owns `brand_name`. A campaign can store `brand_name`
as `"Local name"` and still read that value in `entity_metadata`. If the brand
EventGroup sets it to `"Acme"`, the campaign reads `"Acme"` in
`effective_entity_metadata`. To rename the brand, update `brand_name` on the
brand EventGroup with `UpdateEventGroup`. If the brand is missing or deleted,
the campaign's effective value falls back to `"Local name"`.
