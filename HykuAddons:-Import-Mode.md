_In progress - super rough notes taken from Tom_

for each tenant, 6 queues: 
default
import
export
<tenant>_import_default
<tenant>_import_import
<tenant>_import_export

HykuAddons::ImportMode module is our overrides included in ActiveJob::Base

Portable objects ar found in different ways depending on where they are called from. 

Engine.rb has a list of included modules brought into Jobs.

4 different strategies to find portable object: 
BulkraxEntryBehavior - find bulkrax entry from first argument
PortableActiveFedoraBehavior - use AF entry to find source identifier and use to find bulkrax entry
PortableBulkraxImporterBehavior - defines portable object as the source/subject of a job - works, collections, bulkrax importer before works/collections discovered.
PortableGenericBehavior - either object passed directly and it either has a source identifier or an ID 

## Spec

import_mode_spec.rb

iterate over the strategies, check if queue name is correct depending n the size of the total. 

## Problem

not that the queue assignment is wrong, its that, job are triggered with perform_now, which bypassses the worker queue setup. whatever process has called the job, will immediately perform that job itself. 

## Debugging

inside of sidekiq.yaml add to queues: 

```yaml
---
:queues: 
  - export
  - import
  - default
  - <tenant>_import_import
  - <tenant>_import_default
```

The pass that as an argument to the sidekiq worker in your local environment

Inside of Dashboard Importers section, create an importer with Ubiquity Repositories CSV, using the following file: [bulkrax-import.csv](https://github.com/ubiquitypress/hyku_addons/files/8153991/bulkrax-import.csv)

watch jobs create and added to the /sidekiq interface

## Perform Now

CollectionBehavior#call_collection_job - is one of the places we probably want to change `perform_now` to `perform_later`. However sidekiq cannot access the csv 

HykuAddons::CsvParser#perform_method - here too

## Next steps

want to see it behave in the specs as it would in production
look at logs and see which processes are picking up which jobs 
web seems to run a lot of jobs when importer run, what are they? 
when spec has bulkrax import of over threshold, then that the worker has actually performed the import
bulkrax_dynamic_export_spec.rb - describe bulk assignment
what happens in production mode?

## issues

is this change too complicated for the current dev team to make, when everyone is leaving?
being broken, cannot onboard new clients
big financial implications if it is broken in strange ways and no one can fix it quickly
need a proper staging environment required to ensure that `main` isn't broken
treat branch like a code-spike, inspiration for next developer

