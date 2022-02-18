Querying Solr is _much_ faster than querying Fedora, so this is advisable in almost all circumstances. By using the `ActiveFedora::SolrSerice` you can run queries and then if necessary turn the records back into Hyrax Works via an additional `find` query. 

```ruby
# Example query looks for all works with a creator using the email provided
query_string = "generic_type_sim:Work AND (creator_tesim:\"*#{email}*\")"
docs = ActiveFedora::SolrService.get(query_string, rows: 1_000_000).dig("response", "docs")

# Simple SolrHit wrapper
docs.map { |doc| ActiveFedora::SolrHit.new(doc) }
```  

You could also use the `reify` method to turn the `SolrHit` into the correct work: 

```ruby 
docs.map { |doc| ActiveFedora::SolrHit.new(doc).reify }
```

One thing to note however, is that this will take the work UUID from the SolrHit and perform an `ActiveFedora::find(id)` query for each of them, which is going to be _very_ slow. 