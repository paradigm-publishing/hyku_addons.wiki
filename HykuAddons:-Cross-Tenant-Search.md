# Cross Tenant Search

## Introduction

The cross tenant search is designed to link the data stores of multiple tenants in a single additional Solr index. 

## Implementation

The Search index links to record to its parents tenant by including a key on the record called `account_cname_tesim`, which is added when [indexing a work to Solr](https://github.com/ubiquitypress/hyku_addons/blob/main/app/indexers/concerns/hyku_addons/work_indexer_behavior.rb#L11). 

In order to link the accounts inside of ActiveRecord, we link the search-only accounts to their parent with the use of a `has_many` relationship, [search_accounts](https://github.com/ubiquitypress/hyku_addons/blob/main/app/models/concerns/hyku_addons/account_behavior.rb#L25).

There is a [test](https://github.com/ubiquitypress/hyku_addons/blob/main/spec/models/account_cross_search_spec.rb) to ensure the relationship is available. 

## Migration

For works created before the feature was implemented, there is a [Sidekiq Job](https://github.com/ubiquitypress/hyku_addons/blob/main/app/jobs/hyku_addons/reindex_model_job.rb) to migrate them, adding any required data. 
