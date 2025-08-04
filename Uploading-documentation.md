Docs are stored in the `openmm-docs` S3 bucket, and hosted at <https://docs.openmm.org/>. Docs are automatically built and uploaded to `/development/`. In preparation for a release, copy the `/development/` folder to the release's folder, e.g. `/7.0.0/`, as well as the `/latest/` folder.

## AWS Client

Use the official Amazon client for python

```
pip install awscli
```

## Backup

I like making a backup of a bucket before monkeying with it. Create an empty git repository with `git --init`. Save the following script into a file called `sync.sh`

```bash
# sync.sh
# Run this locally to create a backup
# Put the backup under git revision control.

set -e

if [ "$1" == "--force" ]
then
    arg=""
else
    arg="--dryrun"
fi

aws s3 sync s3://openmm-docs/ ./ --delete --exclude ".git/*" \
    --exclude "sync.sh" --region=us-east-1 $arg

if [ "$1" == "--force" ];
then
    echo "synced!"
else
    echo ""
    echo "This was a dry run. Use --force to actually do the sync"
    echo ""
fi
```

Run this script and commit all the files to your git repository. You can periodically run `sync.sh` and commit the results to create a time-resolved backup of the bucket.

## Do the copy

(replace 7.0.0 with the version number) 

```bash
aws s3 cp --recursive s3://openmm-docs/development s3://openmm-docs/7.0.0 --region=us-east-1
```

You can run the sync script now and your local copy should reflect the new directory.