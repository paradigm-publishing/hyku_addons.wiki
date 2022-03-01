_Work in progress_

Notes from Eds email - 

The account_cname_tesim is stored  in Solr that is each work is storing  the account _cname of the tenant it belongs to,   to help with redirecting from that the shared search page back to the tenant the work belongs to when clicked on.
The account_cname is added when indexing a work to solr, so it exists only in solr because we only need it for redirecting from shared search results. 

https://github.com/ubiquitypress/hyku_addons/blob/main/app/indexers/concerns/hyku_addons/work_indexer_behavior.rb#L11

With that context, we are not specifically storing the parent of a search-only tenant but since that is an activerecord association between search accounts, you can use that to get the parent of  the search tenant.

https://github.com/ubiquitypress/hyku_addons/blob/main/app/models/concerns/hyku_addons/account_behavior.rb#L25

This test shows the search association

https://github.com/ubiquitypress/hyku_addons/blob/main/spec/models/account_cross_search_spec.rb