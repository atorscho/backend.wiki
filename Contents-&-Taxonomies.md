[![Articles](http://i1121.photobucket.com/albums/l510/atorscho/The%20Backend/b8e3f110-b06a-4204-a350-de9ee4f1a5ed_zps8279fbdf.png?t=1420897646)](http://i1121.photobucket.com/albums/l510/atorscho/The%20Backend/Articles_zps90856c98.png?t=1420897647)

**Content Types** are used to create dynamic content. e.g. Articles are a content type with a slug `articles` which have its specific [custom fields](https://github.com/atorscho/backend/wiki/Custom-Fields#content-fields) and its own taxonomies, such as Categories and Tags.

## Portfolio: Practical Example
For example, we want to create a Portfolio. We will need to have `projects` which will be all organized in two taxonomies `sites` and `templates` of `portfolio` taxonomy type.

### Taxonomies & Taxonomy Types
We will first create a new taxonomy type `portfolio` which will hold all our projects.

Next we must create two `portfolio` taxonomies: `sites` and `templates`. They are some sort of folder for our projects. We can have a fully developed website but also a simple static HTML/CSS template.

### Contents, Content Fields & Content Types
Now we create a new content type `project` with some custom fields:
- `clientName` of type `text`: may be nullable in case of a template
- `site` of type `url`: may be nullable in case of a template
- `timePeriod` of type `text`: the time it took to create current project

With all this setup you can start adding your projects, without touching a piece of code!