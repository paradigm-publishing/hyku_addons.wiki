If your indexes get out of sync, you may not be able to delete anything. To resync Fedora and Solr, you can use the following: 

If you are using hyku, you must first do ***AccountElevator.switch!(write your account cname)**
```ruby
ActiveFedora::Base.reindex_everything
```

Also note that you can run the above command via a background job using:
https://github.com/samvera/hyrax/blob/2.x-stable/app/jobs/resolrize_job.rb
````ruby
ResolrizeJob.perform_later
````