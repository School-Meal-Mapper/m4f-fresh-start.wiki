# Steps and Logic Behind Setting up the Vue App
## Guided by Tutorial Video: https://www.youtube.com/watch?v=-DyKeMa5tYY&t=477s
1. $ (In VS Code Terminal) npm install @vue/cli
2. $ npx vue create m4f-fresh-app
3. Set Up Questions
   1. ? Please pick a preset: Manually select features (to have more versatility in options).
   2. ? Check the features needed for your project: 
      1. Choose vue version (Y - to ensure version 2 is chosen to be compatible w BootstrapVue)
      2. Babel (Y - for translation abilities)
      3. TypeScript (N- VS Code already uses it under the hood for autocompletion and it can also be incorporated 
         gradually throughout the project) 
      4. Progressive Web App (PWA) Support (N - combine capability and reach using APIs: wanted to keep initial set-up 
         simple without excessive APIs)
      5. Router (Y - to make customizing and managing URLs easier)
      6. Vuex (Y - to make managing the file infrastructure easier, also chosen in tutorial video)
      7. CSS Preprocessors (N - easier to add to than remove from tech stack)
      8. Linter/Formatter (Y - want to keep using Prettier to help keep formatting clean on the app)
      9. Unit Testing (N - not selected in video)
     10. E2E Testing (N - not selected in video)
   3. ? Choose version of Vue.js: 2.x (**_BootstrapVue NOT compatible w Vue 3.x_**)
   4. ? Use history mode for router? (Y - track changes and versions)
   5. ? Pick a Linter/Formatter config: ESLint + Prettier (used for formatting in previous inheirited version)
   6. ? Pick additional Lint features: Lint on save (not on commit - to catch prettier errors sooner)
   7. ? Where do you prefer placing config for Babel, ESLint, etc.?: in dedicated config files (should avoid overfilling 
      package.json)
4. (after committing file structure so far to Github) $npx @vue/cli add bootstrap-vue (babel/polyfill? : Y)