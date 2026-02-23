Our Nuxt websites follow a consistent file structure, broadly in line with Nuxt standards, as depicted below.

<img width="475" height="932" alt="image" src="https://github.com/user-attachments/assets/d952b610-28b9-4e49-9609-2740200d59e1" />

The top level folder contains base level project infrastructure, most of which will only need to be changed infrequently, as well as community contribution guidelines, the .env file, a number of automatically generated files (like .clversion which contains the component library version which can then be mapped into the DOM for release verification) and some Jenkins control files.

## Fed related folders

* /components contains almost all of the vue files for the site, organised into Base files (invoked by app.vue and broadly structuring the data from the resourceapi), page templates, utilities, and all other modules for displaying CMS data on the site.
* /composables contains js utilities that are needed in multiple locations, like [formatLink](https://github.com/visitscotland/visitscotland-dot-com-frontend/wiki/Links)
* /stores - all vue stores, including the main configStore which contains a lot of site info captured in the Main component
* /public - any assets and images which need to be loaded in the site by url

## Non fed related folders

* /.github contains further contribution guidelines, as well as the CODEOWNERS file which sets people to automatically code review opened PRs. New developers on the project should be added here.
* /.husky controls the automatic pre-commit linting which should help maintain our code style
* /ci contains all of our jenkins config files. Generally speaking only webops should need to work here, unless a specific feature environment needs to be set up to pointing to a specific BRXM instance, in which case copy one of th eexisting templates in /ci/properties
* /plugins contains the code which attaches the Bloomreach SDK to the Nuxt app