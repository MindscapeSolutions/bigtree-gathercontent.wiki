# Welcome
The BigTree GatherContent extension exists to migrate data from a GatherContent project into a new BigTree site.

## Release Notes
### 0.2
The biggest improvement in this release is the ability to map GatherContent fields to BigTree Page fields. For example, if your Navigation Title content is inside a field named "Nav Title" on a tab named "Page Content" in GatherContent, you can set that configuration in this extension's Data Map field.

Available BigTree Page Fields to import are now:
- Page Title
- Navigation Title
- Meta Description
- Meta Keywords

In addition, you can select a BigTree Page Resource to map GatherContent data to. For example, you may have text in GatherContent that you want mapped to the Page Content field on a BigTree page.

### 0.1
An assumption is made that you have a tab labeled "SEO" in each of your GatherContent items in the project with fields labeled "Page Title" and "Meta Description". Until I add some kind of configurator, that logic is hardcoded.

Right now the importer will import everything under GatherContent's Home item and organize them into the same hierarchy in BigTree Pages. The following data is brought over for each page:

- Page Title
- Nav Title
- Meta Description

