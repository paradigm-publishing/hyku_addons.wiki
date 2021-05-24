To find all works, of all different "types", the following allows you to query Solr for all Work IDs and then perform an ActiveFedora query to populate the works instance. This is quicker than querying all of ActiveFedora.  

```      
request = ActiveFedora::SolrService.get('generic_type_sim:Work', fl: [:id], rows: 1_000_000)
request['response']['docs'].pluck('id').each do |id|
  work = ActiveFedora::Base.find(id)

  # ... do stuff
end

```