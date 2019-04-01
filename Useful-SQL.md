## Removing track positions from additionalMetadata

This removes the `positions` field from each element in the `tracks` array of the JSONB `additionalMetadata` column.

```sql
update "Recordings"
set "additionalMetadata" = (
    select jsonb_set("additionalMetadata"::jsonb, '{tracks}', jsonb_agg(tracks)) from (
        select value - 'positions' as tracks
        from jsonb_array_elements("additionalMetadata"->'tracks')
    ) as t
)
where "additionalMetadata" ? 'tracks'
and not ("additionalMetadata"@> '{"tracks": {}}');
```