This repo adds the ability to read and annotate public PDFs using [hypothes.is](https://web.hypothes.is/).  This is based on Mozilla's [pdf.js](https://mozilla.github.io/pdf.js/). The backend adds `PdfViewerController` which renders using [layouts/hyku_addons/pdf_viewer.html.erb](https://github.com/ubiquitypress/hyku_addons/blob/3c27c6db00b15a371c45e07e12559c278270008a/app/views/layouts/hyku_addons/pdf_viewer.html.erb).  This template loads the requried Javascript, plus files required for locales.

# Security

# Updating
Out of the box Hypothes.is will load any PDF given to it via a url parameter. In order to add a second layer of security the scripts were edited to prevent this.  The script now reads the id of a file and creates a url within hyrax only.  See [code](https://github.com/ubiquitypress/hyku_addons/blob/a82bf392fe6a90315670ea76a6d87afb1db17e7b/app/assets/javascripts/hyku_addons/pdf_viewer/web/viewer.js.erb#L1277) here at line 1277:
```
parameters = Object.create(null);

const download_id = location.pathname.split('/')[2]
parameters.url = "/downloads/" + download_id
apiParameters = _app_options.AppOptions.getAll(_app_options.OptionKind.API);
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