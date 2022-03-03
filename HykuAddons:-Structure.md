# HykuAddons: Structure

## Introduction 

HykuAddons is based on the Samvera stack and can be a little confusing at first. There are a number of Ruby Gems which are used to encapsulate specific sets of functionality within Samvera's ecosystem of Gems and ensure that proper code isolation is achieved. This however, means that it can be tricky to find the location of the code that you are working with.  

## Structure 

The basic structure of the Ubiquity Press application, excluding a number of Gems for brevity, can be thought of as follows:

```
                           HykuAddons
                                |
                            HykuBase
                                | 
                       Hyrax-2.x    HykuAPI
       |          |          |        |          |              |               
  HydraEditor  Bulkrax  HyraxOrcid HyraxDOI HyraxHirmeos HyraxAutopopulation 
```

### HykuAddons

[HykuAddons](https://github.com/ubiquitypress/hyku_addons) is a Rails engine consisting of a number of customised behaviors targeted at HykuBase. 

### HykuBase

[HykuBase](https://github.com/ubiquitypress/hyku_base) is an version of Hyku, before they made a number of changes that Ubiquity Press felt was not aligned to their needs. Some new features of Hyku have been cherry picked into HykuBase, however the best end goal is for HykuAddons to be upgraded and set to use the community version. 

Hyku, from which HykuBase was forked, is an extension to Hyrax, which adds support for multiple tenants in a single instance of the application. This is done via the `Account` model, and uses the [Apartment](https://github.com/influitive/apartment) gem to switch between tenants (accounts). 

### Hyrax

HykuBase is pinned to the [Hyrax 2.x-stable](https://github.com/samvera/hyrax/tree/2.x-stable) branch. 

Hyrax contains the majority of the functionality that HykuAddons relies on, and acts as a central point for the majority of the other related Samvera Gems.  

### HykuAPI

[HykuAPI](https://github.com/ubiquitypress/hyku-api) is an open source Ubiquity Press product which creates a number of useful API only endpoints, which return JSON as a response. Ubiquity Press have a proprietary React based frontend that uses the API and allows for much faster response times and a customised interface. 

### HydraEditor

[HydraEditor](https://github.com/samvera/hydra-editor) is where the majority of the Hyrax form related functionality is stored. This includes  the form partial hierarchy (there is a series of subdirectories that are checked in order to find the correct partial for the form field), the Simple Form fields to deal with their version of multiple fields (HykuAddons adds another version which stores JSON, allowing for ordering of field values, which isn't possible using the default non-deterministic Fedora tupples) and all functionality related to working out the correct [Form to render](https://github.com/samvera/hydra-editor/blob/main/app/controllers/concerns/records_controller_behavior.rb#L92-L118). 

### HyraxDOI

[HyraxDOI](https://github.com/samvera-labs/hyrax-doi) is a Gem which deals with all [DOI minting](https://datacite.org/) within HykuAddons. It was first developed for use with Hyrax, then [HykuAddons extensions](https://github.com/ubiquitypress/hyku_addons/blob/69fc24a232d4d5b590f7c00e2b3a0858ad9e105d/app/controllers/concerns/hyku_addons/doi_controller_behavior.rb#L5) were added so that it was able to properly deal with a number of customisations - including JSON Fields. 

### HyraxOrcid

[HyraxOrcid](https://github.com/ubiquitypress/hyrax-orcid), like HyraxDOI, was first developed for Hyrax, then extended to support HykuAddons. The Gem creates an link between a users Hyku profile and their [ORCiD](https://orcid.org/) account. They are then able to sync works that they have contributed to to their ORCiD account, as well as display their professional history on their Hyku profile. 

### Hyrax Autopopulation

[HyraxAutopopulation](https://github.com/ubiquitypress/hyrax-autopopulation) extends the HyraxOrcid Gem, allowing account administrators to import batches of ORCiD profiles and DOIs into their repository.

### Bulkrax

[Bulkrax](https://github.com/samvera-labs/bulkrax) is a Gem responsible for importing batches of customer works and is highly customised within HykuAddons. 

### HyraxHirmeos

[HyraxHirmeos](https://github.com/ubiquitypress/hyrax-hirmeos) is responsible for sending Hyrax works and files (along with their unique identifiers) to OPERAS/HIRMEOS so that Alt-metrics can be collected. Metrics are a traditional way to measure popularity of publications in the scientific community (i.e. how many time a paper has been cited).
