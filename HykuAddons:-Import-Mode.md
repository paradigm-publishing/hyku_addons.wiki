_In progress - super rough notes taken from Tom_

# Import Mode

This article is based around the following [Draft Pull Request](https://github.com/ubiquitypress/hyku_addons/pull/671) that was started by Tom Giles and transcribed from a conversation where Tom explained the work he had completed and issues that had arisen.

## Introduction

The principle was initially to reduce the load on the web nodes by moving allowing customer onboarding imports to be moved to separate worker queues. However, because of the way the Bulkrax Gem is structured and relies on `perform_now` in some circumstances, this didn't resolve many issues and lead to downtime. 

Otherwise issues involve the customers needing to toggle the feature flipper on and back off again afterwards, which was frequently the cause of issues around lost jobs and failure to perform basic admin tasks.   

## Queues

By default 6 queues are creator for each account: 

- default
- import
- export
- `<tenant>_import_default`
- `<tenant>_import_import`
- `<tenant>_import_export`

## Overrides 

HykuAddons contain an override called `HykuAddons::ImportMode`, which is injected into `ActiveJob::Base` inside the Engine. By default this checked if the Flipflop have been enabled and if so, switches the queue name. The main problem with this is that the user must manually enable and disable the process or it will add normal jobs to the wrong queue, then when it is switched back, they will not be executed.  

The PR tries a different approach where by the number of entries is used in order to check whether it is necessary to toggle the queue names.

## Approach

The HykuAddons engine.rb has a list of modules which are injected into different jobs. These modules make up four strategies to find what we are referring to as "portable" objects - Bulkrax uses "importexport":
 
- BulkraxEntryBehavior - Find `Bulkrax::Entry` records from first argument
- PortableActiveFedoraBehavior - Use `ActiveFedora` to find the record source identifier and use that find `Bulkrax::Entry` instance
- PortableBulkraxImporterBehavior - Defines `portable_object` as the source/subject of a job, i.e. works, collections, Bulkrax importer before they are discovered.
- PortableGenericBehavior - Objects are passed directly and it either has a source identifier or an ID 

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

