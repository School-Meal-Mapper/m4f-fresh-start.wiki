# Directory Tree of Project

```
.<─(root: m4f-fresh-start)
├───node_modules
│   └───(lost of folders)
├───public
│   └───images
└───src
    ├───assets
    ├───components
    │   └───results
    ├───districtLogos
    ├───locales
    ├───plugins
    ├───router
    ├───store
    └───views
        ├───data_views
        └───old_pages

```

# Purpose of Each Directory

## /node_modules
This folder will/should not appear in GitHub. It contains all the files for all the plug-ins the app uses including Vue itself. If you ever run your app locally and get an error about a missing file in `/node_modules`, you should try running in terminal: `npm install`. If that still doesn't fix the issue, you should delete the `/node_modules` folder and trying `npm install` again.

## /public
This folder contains the root html file that Vue injects your app into. It also contains files that browsers use to render things like the "favicon", which is the icon on your browser's tabs.

### Important Files and Subfolders
- `/images` - folder containing additional logos and images
- `index.html` - root html file; In the `<head>` element, this is where you can add additional CSS files and import fonts applied throughout the site, or where you add `<meta>` elements for SEO (search engine optimization) and OpenGraph tags. It is also where you add some CDN-based plugins like FontAwesome, which we use to download a lot of the icons we use.
- `favicon.ico` - the browser tab's logo
- `_redirects` - a plain-text file used by Netlify to direct all traffic to index.html rather than other files since M4F is a single-page app where the actual html is injected in

## /src

This is where everything happens! In the `/src`'s root, it contains some important configuration files and JavaScript constants.

- `App.vue` - the main component of any Vue app, it will always be rendered on the page. Therefore, you should only put components and methods that activate no matter what part of the site you are on. It's also a good place to declare global CSS themes.

- `main.js` - the first JS file that is run when the site is loaded. It declares the Vue instance and imports any plug-ins you are using before it starts rendering `App.vue`.

- `backend.js` - declares the `Backend` class which contains static functions for getting data off of our backend (which is currently Google Sheets). Whenever you need to get data from our backend, you should import this class in your Vue components. Feel free to add more functions to this file as our backend expands or changes.

- `allSchoolsData.js` - declares the `allSchoolsBackend` class similar to the regular `backend.js`. However, contains function specifically for checking if a school sponsor is supported. May need to be merged with `backend.js` but it also depends if and how we are moving away from Google Sheets.

- `constants.js` - contains constants like what languages are supported on the site, schools currently selectable from the dropdown, etc. Feel free to add more global constants here as needed.

- `utilities.js` - similar to `constants.js`, but should calculation shortcuts or math-y functions that aren't directly related to a component, but may be used in many components around the site

- `sponsorIndex.js` and `districtData.js` - sponsorIndex.js contains the `sponsorData(abbr)` function, which takes in an abbreviation of a meal sponsor as a string and returns the theming data of that sponsor in a JS object. `districtData.js` is **DEPRECATED**, but it does a similar thing
    - `districtData.js` is deprecated because it just looks to see if a URL contains 'abbr', even if the 'abbr' might be part of some other sponsor's abbreviation. It also declares a lot of variables floating around in some random scope.

- `i18n.js` - a configuration file for i18n-vue which controls our translation function. Look at their documentation for more info.


### /assets and /districtLogos

Contains all of the images and logos used in the site. Currently `/assets` is not being used, but `/districtLogos` should really be moved inside of it.

### /locales

For each of the languages we support there is a JSON file with pre-translated text. The i18n-vue plugin will use these JSON files to translate any static text on the website based on what language the site is currently on.

### /plugins

Only used by Bootstrap-Vue currently, the folder contains plugin files that you do not want to place in `main.js`.

### /router

Contains `index.js` which holds all the routes for the Vue Router. For more information, go to the [Using Vue Router]() page.

### /store

Contains `index.js` which holds set up for VueX. Note that we are not currently using VueX for state management  so we should either decide to remove it to improve performance or switch to using it for things like fetching meal site data.

### /views
* Notice that we have to import --banner-light, --banner-dark, --nav-link-dark, and --accentColor for each page. Each sponsor has specific colors that become the page headers and general background for components. Then we have to reference the colors again in the CSS. Also, we have to set up sponsorTheme, language, darkMode, districtAbbr, districtName, and logoFormat.

* @media provides styling for specific screen sizes, so the majority code can be for a desktop with coded specifications for mobile. Additionally, @media (prefers-color-scheme: dark) is where dark mode specifications can be made.

Contains Vue components below:
- `DataWrapper.vue` is how we route all the pages, so the transitions we can make from the general landing to sponsor landing to the map page are through this file. b-link and :to="{}" is helpful for linking to the next page someone would want to visit. This uses 4 parameters: name which is the file name of the next location, params which contains lang and sponsor. lang is typically set as $route.params.lang and sponsor can vary.

- `MFFLandingPage.vue` is the page the user first visits on https://meals4families.dev. The selection bars for state and school are set up in this file. See methods in the JS part of the file for the algorithm that finds sponsors from our list or reports "Sponsor Not Found". 

- `SponsorNotFoundPage.vue` provides interested parents with a pre-written message to ask providers to collaborate with M4F.

- `SponsorLandingPage.vue` takes the user to a sponsor-specific page with the same 6 buttons: Learn More About Free Meals, Menu and Special Events, Register for Free School-Year Meals, Get Money for Groceries, Not Your Local Meal Provider?, Need Help? Connect With Us!. Each button takes you to a different page. The file has b-button components for each one as well as icons and links to a specific page.

- `LearnFreeMealsPage.vue` is where the "Learn More About Free Meals" button routes to. b-card-header and b-button are for the question block and b-card-text is for the answer. Because the FAQ's in this file are hardcoded, they are not translatable. One fix could be setting up variables in the locales translations if it remains hardcoded.

- `MenuAndInfoPage.vue` is where the "Menu and Special Events" button routes to. b-form-radio-group helps setup the calendar visible on the site.

- `SchoolMealsPage.vue` is where the "Register for Free School-Year Meals" button routes to. This is also hardcoded but with sample text taken from the USDA Prototype Applications. Once the information to be posted is finalized, it should be replaced with relevant information.

- `GroceriesPage.vue` is where the "Get Money for Groceries" button routes to. The content was taken from a collection of resources provided by the family team, but it needs more information. There are b-collapse tags to provide a clean and simple frontend, but the structure is vary similar to the LearnFreeMealsPage.vue and FAQ.vue files.

- The "Not Your Local Meal Provider?" buttons routes back to the M4F landing page created with `MFFLandingPage.vue`.

- The `HelpAndConnectPage.vue` button routes back to `SponsorNotFoundPage.vue`. It would be great if we created a space for users to get technical or general help with the site.

- `FAQPage.vue` is the "Questions and Contact Information" button found in the top right corner. The ul and li class create a list of the contact provider's information with href's linking social media. The accordion class, b-card, and b-button block are the structures we import the Google Sheet's FAQ's into. The code before "||" calls the Spanish translation of the question and the code after "||" calls the English version. The answer follows the same format after the closing b-card-header tag. In the JS, mounted() has the calls for the contact information and questions and answers. 