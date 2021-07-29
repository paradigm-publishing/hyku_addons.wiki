If your indexes get out of sync, you may not be able to delete anything. To resync Fedora and Solr, you can use the following: 

```ruby
ActiveFedora::Base.reindex_everything
```