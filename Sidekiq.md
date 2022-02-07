https://dashboard.demo.ubiquityrepo-ah.website/sidekiq

```
  authenticate :user, lambda {|u| u.roles_name.include? 'admin' } do
    mount Sidekiq::Web => '/sidekiq'
  end
```