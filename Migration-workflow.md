# Migration workflow steps

## v1.0.5 → v1.1.0

Run the steps in order. Steps 2 and 3 belong together: the alembic revision
refuses to start until the mappings of step 2 are in place.

### 1. Put the new index template

The shard and replica counts moved out of the twelve mapping files into a
registered template, so that a cluster can override them without editing a
mapping.

Do not reach for `invenio index init` here, with or without `--force`: it also
creates the indexes, and `--force` only passes `ignore=[400]` to the search
client while the existing-index check in front of it is separate, so on an
instance that already has its indexes it always ends in
`IndexAlreadyExistsError`. Put the templates alone, via `uv run invenio shell`:

```python
from invenio_search import current_search

for name, response in current_search.put_templates():
    print(name, response)
```

A template applies only when an index is created, so this changes nothing about
the existing indexes; their replica count was already lowered by hand on
`mef.test` and `mef`. No index has to be rebuilt either, `number_of_shards`
being unchanged.

### 2. Add the concept association fields to the live mappings

```console
uv run invenio rero es index update-mapping
```

Only if that reports an error on `_association_level`: the index mapped the
field dynamically as a text field, `put_mapping` cannot change the type of an
existing field, and the index has to be rebuilt instead. A rebuild puts the
template of step 1 as well.

```console
uv run invenio rero es index rebuild concepts_idref
uv run invenio rero es index rebuild concepts_gnd
uv run invenio rero es index rebuild concepts_rero
```

### 3. Upgrade alembic

Revision `dcdc05a29568` changes nothing in the database. It only checks that
every concept index maps the association fields as its mapping file declares,
and leaves itself unstamped when one does not, so it can simply be run again
after step 2. It is quick.

```console
uv run invenio alembic upgrade
```

The data rebuild it guards is step 4, and the revision does not run it: alembic
opens a transaction on the migration connection before the first revision runs
and holds it until the last one returns, while a rebuild of this size never
touches that connection for hours. The server closes a connection left idle in
a transaction that long, and the rollback that follows throws away every record
already committed.

### 4. Rebuild the concept associations

```console
uv run invenio utils rebuild-concept-association
```

This reindexes the three concept sources, which is what fills the association
fields, then rebuilds every concept MEF record on the normalised BNF number and
drops the ones left without entity. It drains the indexing queue in the same
process and runs for hours over hundreds of thousands of records: start it
detached, not in a deployment step that can time out.

Each record is committed on its own, so an interrupted run keeps everything it
did. It prints the pid it stopped on and the command that resumes there, for
instance:

```console
uv run invenio utils rebuild-concept-association -t cidref -t cognd -t corero \
  --no-reindex --from-pid 175232768
```

`--no-reindex` is what makes a resume cheap, and it is only correct once the
reindex has run through: it is the reindex that writes the association fields
the rebuild reads.

### 5. Re-harvest the IdRef and then the GND concepts

Both transformations changed, and only a harvest runs a transformation again:
a reindex works from the stored JSON and never sees the MARC. Run them in this
order, IdRef first; the reason is below.

```console
uv run invenio oaiharvester harvestname -n concepts.idref -f 1990-01-01 -5
uv run invenio oaiharvester harvestname -n concepts.gnd -f 1990-01-01 -5
```

On the IdRef side, `trans_idref_identifier` and `trans_idref_relation_pid` now
keep every `033` ark and every `035 $z` number instead of the latest of each.
Neither field reliably carries a `$d`, so the old `max()` kept whichever
happened to come last: a heading that absorbed several BNF records lost all
their numbers but one, and the ark that survived can be the one naming a record
whose number did not. `175232768` is such a record, left with the ark of
`16730386` and the `bf:Nbn` of `14471164`, and it is what the `BNF ARK DISAGREES
WITH bf:Nbn` warnings report. Until the harvest runs they are stored data
errors, not source data errors.

On the GND side, `trans_gnd_bnf_type` is new: it reads the entity subtype GND
states in `075 $b` under `$2 gndspec` and sets `bnf_type` to `Formangabe GND`
or `Sachbegriff GND`.

IdRef goes first because the two harvests do not contribute the same thing.
`bnf_type` is read by nothing outside the transformations, so the GND harvest
leaves the IdRef side exactly the index step 4 already gave it. The IdRef
harvest, on the other hand, rewrites `_association_identifier`, the field both
sides look each other up by, adding the numbers the old rule dropped. Harvesting
GND first would run every one of its lookups against an IdRef index still
missing them. It would converge anyway, the IdRef harvest making the same links
from its own side, but only for the records it actually rewrites, and `--md5`
skips the rest.

`--md5` stays safe on both: the checksum is computed on the transformed record,
so the added identifiers and the new field change it and the record is written,
while a record that really did not change is skipped. Each re-harvests a whole
set and is long-running.

Both have to run after the previous step, not before it. A harvest links every
record it writes, and the association fields it looks the counterpart up by are
written by the `before_record_index` signal, so they exist only for records
indexed since. Harvesting first would search an index where no counterpart
states its identifier yet, and link nothing.

### 6. Verify

Via `uv run invenio shell`:

```python
from rero_mef.concepts import ConceptMefRecord

linked = ConceptMefRecord.search().filter("exists", field="idref").filter("exists", field="gnd")
print(f"concept MEF: {ConceptMefRecord.count()}, with an idref and a gnd: {linked.count()}")
```

Re-applying the mappings reports one line per index, which is the quickest way
to see that none of them drifted:

```console
uv run invenio rero es index update-mapping
```

### Nothing to do for

The rest of the release is development-only: the docker and test stack, the
`scripts/` changes, the generated development certificates and the lint
updates.

`fix: update invenio-cache and adapt variables` renamed the cache type,
`INVENIO_CACHE_TYPE=redis` becoming `INVENIO_CACHE_TYPE=RedisCache`, but only
in `docker-services.yml` and the test fixtures. Flask-Caching 2.4 accepts both
spellings, so a ConfigMap still stating `redis` keeps working and can be
aligned whenever convenient. Nothing else needs a ConfigMap change, unlike
v0.17.0.


## `v0.17.0` --> `v1.0.1`

#### all_mef alias
```shell
uv run invenio utils all_mef_alias
```

#### change mapping
```shell
uv run invenio rero es index update-mapping
uv run invenio rero es index rebuild concepts_idref
uv run invenio rero es index rebuild concepts_gnd
uv run invenio rero es index rebuild concepts_mef
uv run invenio rero es index rebuild places_idref
uv run invenio rero es index rebuild places_gnd
uv run invenio rero es index rebuild places_mef
uv run invenio rero es index rebuild viaf
uv run invenio rero es index update-mapping
```

#### Upgrade alembic
```shell
uv run invenio alembic upgrade
```

#### Fix stale/missing `deleted` flags on MEF records

   `DeletedStateExtension` (rero_mef/extensions/deleted.py, added in 017580c)
   propagates a source entity's `deleted` date onto its MEF aggregate, but
   only runs on record create/commit. MEF records whose linked source was
   deleted *before* v1.0.1 landed were never touched by it, so their
   `deleted` field can be stale or missing. Run this once to walk every MEF
   record, re-run the same propagation logic, and persist+reindex only the
   ones that actually change:

```python
# uv run invenio shell
from rero_mef.agents.mef.api import AgentMefRecord
from rero_mef.concepts.mef.api import ConceptMefRecord
from rero_mef.places.mef.api import PlaceMefRecord
from rero_mef.extensions.deleted import DeletedStateExtension

ext = DeletedStateExtension()
total = 0
errors = []
for mef_cls in [AgentMefRecord, ConceptMefRecord, PlaceMefRecord]:
    for record in mef_cls.get_all_records():
        before = record.get("deleted")
        try:
            changed = ext._propagate_deleted(record)
        except Exception as exc:
            print(f"{mef_cls.name} {record.pid}: SKIPPED ({exc!r})")
            errors.append((mef_cls.name, record.pid, repr(exc)))
            continue
        if changed:
            print(f"{mef_cls.name} {record.pid}: deleted {before!r} -> {record.get('deleted')!r}")
            try:
                record.commit()
                record.dbcommit(reindex=True)
                total += 1
            except Exception as exc:
                print(f"{mef_cls.name} {record.pid}: SAVE FAILED ({exc!r})")
                errors.append((mef_cls.name, record.pid, repr(exc)))

print(f"\nDone -- {total} MEF record(s) fixed, {len(errors)} skipped.")
if errors:
    print("Skipped (needs manual look — likely a dangling $ref to a purged source entity):")
    for name, pid, exc in errors:
        print(f"  {name} {pid}: {exc}")
```

#### VIAF harvesting changed (no script — infra change)

   The old VIAF OAI-PMH pull is non-functional as of 58184d0. The new
   pull-based `invenio agents harvest-viaf` command needs to be wired into
   your cron/k8s CronJob outside this repo, or VIAF silently stops updating
   after the upgrade.

## `v0.16.0` --> `v0.17.0`

### ConfigMap
- INVENIO_APP_ALLOWED_HOSTS -> INVENIO_TRUSTED_HOSTS
- replace `INVENIO_SQLALCHEMY_POOL_RECYCLE` by `INVENIO_SQLALCHEMY_ENGINE_OPTIONS: '{ "pool_recycle": 360 }'`
- set the config in the sqlalchemy container/server by setting `PGOPTIONS` to `-c statement_timeout=30s -c idle_in_transaction_session_timeout=60s`
- add `PYTHONWARNINGS: ignore`

### Database ###

#### Clean alembic db from `invenio_oaiserver`
```python
from invenio_db import db
from sqlalchemy import text
db.session.execute(text("DELETE from alembic_version where version_num = '5d25c1981985'"))
db.session.commit()
```

#### Upgrade alembic
```shell
uv run invenio alembic upgrade
```

### ES ###

#### test mapping
```shell
uv run invenio rero es index update-mapping
```

## `v0.15.0` --> `v0.16.0`

### DB
#### create new tables
```shell
poetry run invenio db create
```

### Mapping ###
#### Elasticsearch ####
```shell
poetry run invenio rero es index update-mapping
```

### create ES mapping
```shell
poetry run invenio index create  -b rero_mef/places/gnd/mappings/v7/places_gnd/gnd-place-v0.0.1.json 'places_gnd-gnd-place-v0.0.1-20240808'
poetry run invenio index create  -b rero_mef/concepts/gnd/mappings/v7/concepts_gnd/gnd-concept-v0.0.1.json 'concepts_gnd-gnd-concept-v0.0.1-20240808'

```
#### aliases
```python
from invenio_search import current_search_client
current_search_client.indices.put_alias('places_gnd-gnd-place-v0.0.1-20240808', 'places_gnd')
current_search_client.indices.put_alias('places_gnd-gnd-place-v0.0.1-20240808', 'places_gnd-gnd-place-v0.0.1')
current_search_client.indices.put_alias('concepts_gnd-gnd-concept-v0.0.1-20240808', 'concepts_gnd')
current_search_client.indices.put_alias('concepts_gnd-gnd-concept-v0.0.1-20240808', 'concepts_gnd-gnd-concept-v0.0.1')

```

### move indexes
```shell
index_name=`poetry run invenio rero es index info -i concepts_idref`
echo $index_name
poetry run invenio rero es index move concepts_idref $index_name concepts_idref-idref_concept-v1.0.0-20240808 -v
poetry run invenio index delete $index_name

index_name=`poetry run invenio rero es index info -i concepts_rero`
echo $index_name
poetry run invenio rero es index move concepts_rero $index_name concepts_rero-rero_concept-v1.0.0-20240808 -v
poetry run invenio index delete $index_name

index_name=`poetry run invenio rero es index info -i concepts_mef`
echo $index_name
poetry run invenio rero es index move concepts_mef $index_name concepts_mef-mef_concept-v1.0.0-20240808 -v
poetry run invenio index delete $index_name

index_name=`poetry run invenio rero es index info -i places_idref`
echo $index_name
poetry run invenio rero es index move places_idref $index_name places_idref-idref_place-v1.0.0-20240808 -v
poetry run invenio index delete $index_name
```

#### test mapping
```shell
poetry run invenio rero es index update-mapping
```


#### Database ####
```shell
poetry run invenio alembic upgrade
```

#### OAI Harvesting ####
```shell
poetry run invenio oaiharvester initconfig ./data/oaisources.yml -u
poetry run invenio oaiharvester harvestname -n concepts.idref -o -5 -f 1990-01-01
poetry run invenio oaiharvester harvestname -n concepts.gnd -o -5 -f 1990-01-01
poetry run invenio oaiharvester harvestname -n places.idref -o -5 -f 1990-01-01
poetry run invenio oaiharvester harvestname -n places.gnd -o -5 -f 1990-01-01

poetry run invenio oaiharvester set-last-run -n agents.idref -d 2024-10-01
poetry run invenio oaiharvester set-last-run -n agents.gnd -d 2024-10-01
poetry run invenio oaiharvester set-last-run -n concepts.idref -d 2024-10-01
poetry run invenio oaiharvester set-last-run -n concepts.gnd -d 2024-10-01
poetry run invenio oaiharvester set-last-run -n places.idref -d 2024-10-01
poetry run invenio oaiharvester set-last-run -n places.gnd -d 2024-10-01
```

## `v0.14.0` --> `v0.15.0`

### Mapping ###
#### Elasticsearch ####
```shell
poetry run invenio rero es index update-mapping
```

#### Database ####
```shell
poetry run invenio alembic upgrade

# on `gelatine` (`eponine` test) clean WAL
ls -ltr /database/archive/
pg_archivecleanup /database/archive/`last file from archive`
```

## `v0.12.0` --> `v0.14.0`

### create ES mapping
```shell
poetry run invenio index create  -b rero_mef/places/mef/mappings/v7/places_mef/mef-place-v0.0.1.json 'places_mef-mef-place-v0.0.1-20230823'
poetry run invenio index create  -b rero_mef/places/idref/mappings/v7/places_idref/idref-place-v0.0.1.json 'places_idref-idref-place-v0.0.1-20230823'
```
#### aliases
```python
from invenio_search import current_search_client
current_search_client.indices.put_alias('places_mef-mef-place-v0.0.1-20230823', 'places_mef')
current_search_client.indices.put_alias('places_mef-mef-place-v0.0.1-20230823', 'places_mef-mef-place-v0.0.1')
current_search_client.indices.put_alias('places_idref-idref-place-v0.0.1-20230823', 'places_idref')
current_search_client.indices.put_alias('places_idref-idref-place-v0.0.1-20230823', 'places_idref-idref-place-v0.0.1')

```
#### test mapping
```shell
poetry run invenio rero es index update-mapping
```

###  create DB tables
```
poetry run invenio db create
```

### OAIHarvesterConfig
```shell
poetry run invenio oaiharvester initconfig ./data/oaisources.yml
```

### populate places
```shell
poetry run invenio oaiharvester harvestname -n places.idref -o -5 -f 1990-01-01
````

### populte timelaps
```shell
poetry run invenio oaiharvester harvestname -n concepts.idref -o -5 -f 1990-01-01
```

### create new kubernets CronJob for places.


## `v0.11.0` --> `v0.12.0`

### update ES mapping
```shell
poetry run invenio rero es index update-mapping

name=concepts_idref
index_name=`poetry run invenio rero es index info -i ${name}`
echo $index_name
poetry run invenio rero es index move ${name} $index_name concepts_idref-idref-concept-v0.0.1-20230725 -v
poetry run invenio index delete $index_name

name=concepts_rero
index_name=`poetry run invenio rero es index info -i ${name}`
echo $index_name
poetry run invenio rero es index move ${name} $index_name concepts_rero-rero-concept-v0.0.1-20230725 -v
poetry run invenio index delete $index_name

name=concepts_mef
index_name=`poetry run invenio rero es index info -i ${name}`
echo $index_name
poetry run invenio rero es index move ${name} $index_name concepts_mef-mef-concept-v0.0.1-20230725 -v
poetry run invenio index delete $index_name

name=viaf
index_name=`poetry run invenio rero es index info -i ${name}`
echo $index_name
poetry run invenio rero es index move ${name} $index_name viaf-viaf-v0.0.1-20230725 -v
poetry run invenio index delete $index_name


poetry run invenio rero es index update-mapping
```


### run alembic migration scripts : 
```shell
poetry run invenio alembic upgrade
```


