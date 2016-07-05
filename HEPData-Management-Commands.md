## Populate your instance

```python
# -i inspire ids to be loaded as a comma separated list, prepended with ins
# -t should a tweet be sent to announce this record. True or False.
# -rc should the Elastic Search index be recreated? True or False
hepdata populate -i 'ins1394865,ins1311487' -rc False
```

## Continuos Migration

CeleryBeat runs every day to update or add any records that have been added to the new system. You can run the same command manually via

```python
hepdata add_or_update # this will go back to find records updated since yesterday
hepdata add_or_update -d 20160401# will go back to find records updated since 1st April 2016 and update them.
```

## Migrating

To find and load all submissions not yet in HEPData. This uses the allids URL from the old hepdata and finds the inspire ids that haven't been loaded automatically, then loads them. 

```python
# -s start index from incoming list of hepdata ids
# -e end index from incoming list of hepdata ids
# -m should only missing records be migrated
# -y The year to load records from.

# Load all missing records.
hepdata migrate -m True
# Load all records updated or created in 2013.
hepdata migrate -d 2013
# Load all records updated or created since the 20th June 2016.
hepdata migrate -d 20130620
# Load all records from index position 5000 onwards
hepdata migrate -s 5000
# Load all records from index position 0 to 1000
hepdata migrate -s 0 -e 1000
# Load all records from index position 1000 to 1500
hepdata migrate -s 1000 -e 1500

```

**Note, you will have to reindex when this loading finishes. The command runs all migrations on celery, so although it will execute immediately, it will not have loaded all files yet. You can check the status of the load by looking at the celery logs on the task nodes (in production).**

``` tail -f /var/log/supervisor/celery-worker.err ```

## Unload Records
This requires the record id, not the inspire id.
__Unloading by inspire id will come soon.

```python
hepdata unload -r '1,2,3,4'
```

## Load Records
```python
# -i inspire ids to be loaded as a comma separated list, prepended with ins
# -t should a tweet be sent to announce this record. True or False.

hepdata load -i 'ins1262703,...,insxxxxxxx' -t True
```

## Reindexing

This command has a number of options. They are all optional however. By default the index won't be recreated, and all records will be indexed.

```python
# -b indicates the batch size (how many records to index at a time)
# -s indicates the start record index
# -rc True indicates if the index should be recreated
hepdata reindex -b 25 -s 0 -rc True
```

## Test Utils

Below are a list of commands that may be used to perform some functions that are common to our migration process. These are used mainly for testing purposes however. 

### Find and remove duplicates

```python
hepdata find_duplicates_and_remove
```

### Get missing records

Check which records have yet to be loaded from the existing HEPData Instance

```python
hepdata get_missing_records
```