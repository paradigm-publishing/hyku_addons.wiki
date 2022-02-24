For an example PR illustrating how to add a field to an existing work type, [See here](https://github.com/ubiquitypress/hyku_addons/commit/370286467fa6d7531c4fb1082175e5819300dc64)

## Example PR

For an example PR illustrating how to migrate a work type from the legacy configuration to the schema YAML, [See here](https://github.com/ubiquitypress/hyku_addons/pull/660)

Below are the steps to migrate an existing work to the Schema YAML.

## Step 1

```bash
docker-compose exec web rails app:hyku_addons:model:generate_schema[anschutz_work]
```

## Step 2

Manually compare the generated schema created in `config/metadata/anschutz_work.yaml` to the form which is shown in your locally development environment. 

![image](https://user-images.githubusercontent.com/1199977/154705554-c2176e8d-7af3-4d9c-9e8c-25703c521963.png)
![image](https://user-images.githubusercontent.com/1199977/154705672-e3344f82-ca32-49ce-ac99-2fb5610b4252.png)

The schema generator will try its best to work out the correct fields and their settings (multiple, primary etc), however for subfields like Creator/Contributor/Editor/Funder etc, it is not possible, so pay close attention to the JSON fields. 

There maybe differences in how the select fields are generated. You should be able to find most fields by consulting the existing schema YAML files. 

Examples of common and more complicated field definitions can also be found here: https://github.com/ubiquitypress/hyku_addons/wiki/HykuAddons:-Creating-new-work-types#schema-examples

## Step 3

Convert the existing Work/Form/Indexer/Presenter classes to use the correct Schema Concerns, as illustrated here: 
https://github.com/ubiquitypress/hyku_addons/wiki/HykuAddons:-Creating-new-work-types#adding-the-required-concerns

You will have to leave the `Hyrax::DOI` modules, but replace the `HykuAddons` concerns with the new `HykuAddons::Schema` versions. If you are unsure, consult one of the already converted modules, Uva or UbiquityWorkTemplate. 

For the work model, it should look similar to this - `app/models/anschutz_work.rb`: 

```ruby
class AnschutzWork < ActiveFedora::Base
  include ::Hyrax::WorkBehavior
  include Hyrax::DOI::DOIBehavior
  include Hyrax::DOI::DataCiteDOIBehavior

  include HykuAddons::Schema::WorkBase
  include Hyrax::Schema(:anschutz_work)
  include ::Hyrax::BasicMetadata

  self.indexer = AnschutzWorkIndexer
  
  validates :title, presence: { message: "Your work must have a title." }
end
```

The form - `app/form/hyrax/anschutz_work_form.rb`

```ruby
module Hyrax
  class AnschutzWorkForm < Hyrax::Forms::WorkForm
    include Hyrax::DOI::DOIFormBehavior
    include Hyrax::DOI::DataCiteDOIFormBehavior

    include ::HykuAddons::Schema::WorkForm
    include Hyrax::FormFields(:anschutz_work)

    self.model_class = ::AnschutzWork
  end
end
```

The presenter - `app/hyrax/presenters/anschutz_work_presenter.rb`: 

```ruby
module Hyrax
  class AnschutzWorkPresenter < Hyrax::WorkShowPresenter
    include ::HykuAddons::WorkPresenterBehavior
    include ::HykuAddons::Schema::Presenter(:anschutz_work)
    include ::HykuAddons::PresenterDelegatable
  end
end
```

The indexer - `app/indexers/anschutz_work_indexer.rb`

```ruby
class AnschutzWorkIndexer < Hyrax::WorkIndexer
  include Hyrax::Indexer(:anschutz_work)
  include Hyrax::IndexesBasicMetadata
  include Hyrax::IndexesLinkedMetadata
end
```
## Step 4

Change the "locale" in the properior (super-admin) account settings to ensure you are seeing exactly what the production tenant is supposed to look like.

Reload your development environment and make sure everything is loading correctly.

## Step 5

Testing. 

## Issues you may run into

The `license` and `rights_statement` fields need to be set as multiple, or they will be cast as multiple in the [Model Actor](https://github.com/samvera/hyrax/blob/main/app/actors/hyrax/actors/base_actor.rb#L93).

### Controlled Properties

`undefined method `controlled_properties' for #YourModel` means you have forgotten to include the `include ::Hyrax::BasicMetadata` concern inside your Work Type model class.