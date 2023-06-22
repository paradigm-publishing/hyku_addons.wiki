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

## Usage

* visit https://<tenant-website>/sso/login 
* You will see a button to login via SSO

## API Usage

* `sso_enabled` is exposed to allow the front-end to enable or disable this functionality
