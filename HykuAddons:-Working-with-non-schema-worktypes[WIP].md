## Adding a new field to a non schema worktype
Below are the steps for adding a new field to an existing non schema worktype. Please refer to [this pull request](https://github.com/ubiquitypress/hyku_addons/commit/370286467fa6d7531c4fb1082175e5819300dc64) which is an example of adding the field `repository_space` to the Anschutz worktype, links 

1. **Find appropriate RDF predicate**  
Using the list of RDF vocabs [here](https://github.com/ruby-rdf/rdf-vocab#vocabularies) find a predicate that matches the data that you are creating a field for. Make sure that the predicate is not one that is already in use for another field as this will cause the data to save over the old field. 

2. **Add the new field to the model**  
Find the model of the worktype you are adding the field to, in the above example it is [Anschutz Work model](https://github.com/ubiquitypress/hyku_addons/blob/main/app/models/anschutz_work.rb)

3. **Add the new field to the work types work form**  
Find the [work form](https://github.com/ubiquitypress/hyku_addons/blob/main/app/forms/hyrax) for the worktype you are adding the field too. Add the name of the field in the `add_terms` array of the form. Place it in the position you want it to appear on the form as the order of this array determines the order of the fields on the form. Add the field to the list of permitted params and if you want it to be required also add it into the `required_fields` array. If the field needs to be above the "Additional fields" section of the deposit form, add the field to the array in the `primary_terms` method

4. **Add the field to general work_form and solr_document**  
For the field to appear on the worktypes deposit form, it needs to be added to the `avalible_terms` array in the [work_form file](https://github.com/ubiquitypress/hyku_addons/blob/main/app/forms/concerns/hyku_addons/work_form.rb) which is included in all worktype specific forms.
The field also need to be added to the [solr_document_behavior](https://github.com/ubiquitypress/hyku_addons/blob/main/app/models/concerns/hyku_addons/solr_document_behavior.rb).

5. **If the field is a drop down field, add a service and authority**  
All of the services follow the exact same format and are found in [this folder](https://github.com/ubiquitypress/hyku_addons/tree/main/app/services/hyku_addons). To populate the drop down, add an authority in the [authorities folder](https://github.com/ubiquitypress/hyku_addons/tree/main/config/authorities). The file should follow the naming convention `field_name-TENANTNAME` or `field_name-WORK_TYPE`. You will need to run the Hyku Addons installer again for the new authority to be registered.

6. **Create a view partial for the new fields**  
The view partials are found [here](https://github.com/ubiquitypress/hyku_addons/tree/main/app/views/records/edit_fields)

7. **Add field to work API**  
Add the field the the [work api](https://github.com/ubiquitypress/hyku_addons/blob/main/app/views/hyku/api/v1/work/_work.json.jbuilder)
