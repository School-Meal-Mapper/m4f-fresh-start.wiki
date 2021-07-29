# Styling & Components

## Page Layout and Spacing

The class "page" helps to control the vertical sizing of elements on the page. Using this class sets flex-grow:1.

Here is an example from the meal site location search Results page:
  <div id="result-page" class="page"> 



When adding a new page, give the page an id or class for the root element, then in each component used on the page, set the root element so that flex-grow: 1.

Here is an example from the FAQ page:

<template>
  <div id="faqs">
#faqs {
  flex-grow: 1;
}



TO-DO: We should make a page class so that we don't have to declare flex-grow: 1 






- Header
- Footer
- Grid
- Dynamic Sizing


## Components
The M4F app uses off-the-shelf components that are available from Bootstrap. The full list of components can be found on [the Bootstrap components page](https://bootstrap-vue.org/docs/components)

Using components from Bootstrap is preferred because (1) they are easy to deploy and (2) the components are developed with accessibility features in mind and they work well with screen readers.

We use the following types of components in our app:

[Cards](https://bootstrap-vue.org/docs/components/card)

Cards are used for the abbreviated details and the expanded details cards in the Results list. Card sizing is controlled with 4 sizing parameters (padding, margin, width and max-width).

.result-card {
  background-color: white;
  color: black;
  padding: 25px 40px;
  margin: 20px 0 0 0;
  width: 100%;
  max-width: 850px;
}

Navbar - We use this for the header

[Buttons](https://bootstrap-vue.org/docs/components/button)
< Add any notes about particular button styling >

Many of our buttons have icons included within the button. Learn more about how to style icons and use them within buttons at 
[the Bootstrap icons page.](https://bootstrap-vue.org/docs/icons)


Search Bar - we use b-form input https://bootstrap-vue.org/docs/components/layout#default-container

Accordian - <b-collapse> 



