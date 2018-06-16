If first backups [or test-restores] on empty buckets are failing on an European Amazon S3 bucket, add this command line option to the two duplicity commands on lines 646 and later of `openspace42/bash-functions/functions/backup_restore`:

`--s3-use-new-style --s3-european-buckets`

as such:

```
if [ "${1:-null}" = "backup" ]
then
    duplicity --s3-use-new-style --s3-european-buckets --progress --allow-source-mismatch ${FULL} [...]
else
    duplicity --s3-use-new-style --s3-european-buckets "${DEST}" [...]
fi
```