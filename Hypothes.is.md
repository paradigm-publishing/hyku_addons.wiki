This repo adds the ability to read and annotate public PDFs using [hypothes.is](https://web.hypothes.is/).  This is based on Mozilla's [pdf.js](https://mozilla.github.io/pdf.js/). The backend adds `PdfViewerController` which renders using [layouts/hyku_addons/pdf_viewer.html.erb](https://github.com/ubiquitypress/hyku_addons/blob/3c27c6db00b15a371c45e07e12559c278270008a/app/views/layouts/hyku_addons/pdf_viewer.html.erb).  This template loads the requried Javascript, plus files required for locales.

# Security and Permissions
Hyku Addons uses standard Rails CORS setup and therefore any documents which are not on the same origin will be blocked.  This means that the easiest way to serve files to Hypothes.is. 
Annotation is only possible for public PDF files.  It is therefore necessary to override the `actions` partial for file sets.  The logic for this partial might now seem complex, but in essence we check to see whether the user can perform more than one action on the file and render a list of actions if they can.  Otherwise a button is rendered.  Some user permission allow the user to perform multiple actions on the file.  See [here](https://github.com/ubiquitypress/hyku_addons/blob/cd5223179286ac5d75568ff6c773798d342d650a/app/views/hyrax/file_sets/_actions.html.erb#L8) for more details.


# Updating
Out of the box Hypothes.is will load any PDF given to it via a url parameter. In order to add a second layer of security the scripts were edited to prevent this.  The script now uses the id in the hyrax download_url for a file_set and creates a url within hyrax only.  See [code](https://github.com/ubiquitypress/hyku_addons/blob/a82bf392fe6a90315670ea76a6d87afb1db17e7b/app/assets/javascripts/hyku_addons/pdf_viewer/web/viewer.js.erb#L1277) here at line 1277:
```
parameters = Object.create(null);

const download_id = location.pathname.split('/')[2]
parameters.url = "/downloads/" + download_id
apiParameters = _app_options.AppOptions.getAll(_app_options.OptionKind.API);
```
The download_id is generated in the actions list (see [code](https://github.com/ubiquitypress/hyku_addons/blob/2bd8aec73d93ad5fbca8c10c1e588c3da0bfe5f4/app/views/hyrax/file_sets/_actions_list.html.erb#L48) here):
```
download_id = hyrax.download_url(file_set.id).split("/")&.last&.split("?")&.first
```
Previous code:
```
parameters = Object.create(null);

if (typeof file === "string") {
  _this7.setTitleUsingUrl(file);

  parameters.url = file;
} else if (file && "byteLength" in file) {
  parameters.data = file;
} else if (file.url && file.originalUrl) {
  _this7.setTitleUsingUrl(file.originalUrl);
  parameters.url = file.url;
}

apiParameters = _app_options.AppOptions.getAll(_app_options.OptionKind.API);
```
 
If hypothes.is update their scripts and you wish to update them in this repo, the above change or equivalent will need to be made to the new script.