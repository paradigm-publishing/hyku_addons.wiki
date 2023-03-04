Prerequsites:
- visit https://dashboard.workos.com/signin?redirect=/get-started
- Setup a workos connection 
- Setup a workos oganisation
- login into any of the hyku pods

Given:

https://dashboard.demo.ubiquityrepo-ah.website/

cname = dashboard.demo.ubiquityrepo-ah.website
organisation_id = **** comes from work os**** 

WHEN: 

rails hyku_addons:sso:enable[cname,organisation_id]

THEN:

you will see , 

SSO Enabled for dashboard.demo.ubiquityrepo-ah.website

THEN:

visit https://dashboard.demo.ubiquityrepo-ah.website/sso/login 

and you will be logged into the dashboard!

On the api, i have eposed sso_enabled. 

The front end can use this to enable or disable functionality.


