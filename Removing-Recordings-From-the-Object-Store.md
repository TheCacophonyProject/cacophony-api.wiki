This will be automated at some point but for now...

# Get listing from object store

```
mc ls --json --recursive cac/fullnoise01 | jq --raw-output '.key' > minio.all
```

# Get object store keys in use

On 10.0.0.1:

```
$ sudo -u postgres psql cacodb02
\a
\t on
\o /tmp/postgres.all

select "fileKey" as k from "AudioRecordings" where "fileKey" is not null
union
select "fileKey" as k from "Recordings" where "fileKey" is not null
union
select "rawFileKey" as k from "Recordings" where "rawFileKey" is not null;
```

Copy postgres.all back to 10.0.0.2

# Determine what can be removed

In Python:

```
minio = set('minio.all')
postgres = set('postgres.all')

remove = minio - postgres

with open('remove.all', 'w') as f:
    for x in remove:
        f.write('cac/fullnoise01/' + x)
```

# Remove the unneeded objects

```
mc rm --stdin --force < remove.minio
```

