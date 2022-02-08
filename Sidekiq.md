


# Local Development
The easiest way to ensure sidekiq is working for your local tenant is to add queues to the sidekiq.yml in the internal_test_hyku. For a tenant called demo add the following lines to the yaml:
```
:queues:
  - default
  - import
  - export
  - demo_import_import
  - demo_import_default
```

# Web Interface
You can monitor workers and jobs from the Sidekiq Web Interface.  Click here to access this on AH: 
[https://dashboard.demo.ubiquityrepo-ah.website/sidekiq](https://dashboard.demo.ubiquityrepo-ah.website/sidekiq)

Note that this is only available to logged in admin users.  This is configured in the routes file:

```
  authenticate :user, lambda {|u| u.roles_name.include? 'admin' } do
    mount Sidekiq::Web => '/sidekiq'
  end
```

# Deployment
In order to move the workers on to the latest release you will need to run the following commands
```