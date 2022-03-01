_Work in progress_

Notes from Eds email - 

The account_cname_tesim is stored  in Solr that is each work is storing  the account _cname of the tenant it belongs to,   to help with redirecting from that the shared search page back to the tenant the work belongs to when clicked on.
The account_cname is added when indexing a work to solr, so it exists only in solr because we only need it for redirecting from shared search results. 

https://github.com/ubiquitypress/hyku_addons/blob/main/app/indexers/concerns/hyku_addons/work_indexer_behavior.rb#L11

With that context, we are not specifically storing the parent of a search-only tenant but since that is an activerecord association between search accounts, you can use that to get the parent of  the search tenant.

https://github.com/ubiquitypress/hyku_addons/blob/main/app/models/concerns/hyku_addons/account_behavior.rb#L25

This test shows the search association

https://github.com/ubiquitypress/hyku_addons/blob/main/spec/models/account_cross_search_spec.rb

That will only happen for works  created before the shared search feature was deployed.  We created the Sidekiq  job below to run against such works  either model by model using the Sidekiq job below  or using the reindex_available works jobs to go throw  all models at once. For a single work just call update_index on it.

https://github.com/ubiquitypress/hyku_addons/blob/main/app/jobs/hyku_addons/reindex_model_job.rb

We have ran that on Denver and Colorado and I think partially on AH / colorado demo/ denver demo. Partially because when it failed we did not run it again after fixing the code. 
But all production colorado and denver works should have account_cname populated because  I ran that job for all of them.