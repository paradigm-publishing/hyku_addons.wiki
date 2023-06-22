## Prerequsites:
- visit https://dashboard.workos.com/signin?redirect=/get-started
- Setup a workos connection 
- Setup a workos oganisation
- Add the `redirect URL` to workos dashboard. It should be `url-of-tenant/sso/login`

## Setup

Example Tenant Website: `https://dashboard.demo.ubiquityrepo-ah.website/`

### Variables
* `cname` = `dashboard.demo.ubiquityrepo-ah.website`
* `organisation_id` = **** comes from work os**** 

### Execute
In any hyku pod in kubernetes run: `rails hyku_addons:sso:enable[cname,organisation_id]`

## Output

`SSO Enabled for dashboard.demo.ubiquityrepo-ah.website`

THEN:

visit https://dashboard.demo.ubiquityrepo-ah.website/sso/login 

and you will be logged into the dashboard!

On the api, i have exposed sso_enabled. 

The front end can use this to enable or disable functionality.


