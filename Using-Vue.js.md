# About Vue.js

Vue.js a JavaScript UI framework similar to React and Angular that allows developers to write reusable UI elements and integrate layout (HTML), styling (CSS), and scripting (JS) all together.

The main advantage with using a framework is that the UI becomes **reactive**. This means that each individual component on a page will only update when their properties or data changes. This can make websites faster, as normally, changing HTML structure with JS can be very slow. If you want to learn more about why it's slow and how do frameworks speed it up, lookup what DOM and virtual DOMs are.

# A Vue File's Structure

If you know the basics of HTML, CSS, and JS, this should be quite familiar to you!

Vue files consist of three sections: `<template>`, `<script>`, and `<style>`. Open upp the `App.vue` file to get a reference of what this looks like.

## `<template>`
In the `<template>` section, you can see it looks to be pure HTML, and it basically is with some slight modifications. 

The first rule is that `<template>` can only have one root HTML element inside of it. For example, let's say you are making an article like this:

```html
<template>
    <h1> Article Title Here </h1>
    <p> Article content here. Lorem ipsum was something blah blah. </p>
</template>
```

This would cause an error and so the easiest way to fix this is to wrap these elements in a div:
```html
<template>
    <div>
        <h1> Article Title Here </h1>
        <p> Article content here. Lorem ipsum was something blah blah. </p>
    </div>
</template>
```

A second modification is that you can insert JavaScript strings into an element's body  using the `{{ }}` structure, aka. "template syntax", aka. "mustache syntax".

Example:
```vue
<!-- pretend in <script>, x = "Hello world." -->
<template>
    <p class="JS-text">{{ x }}</p>
</template>
```
Then this will produce:
<p>Hello world.</p>

The third modification is a big one and it is known as Vue's **directives**. Directives adds basic logic, data, and event controls into the html templates. Directives are always prefixed with `v-`, `:`, or `@` and are defined as part of an element's tag. There are a lot of directives, but the most important ones are below:

### Vue Directives:

You can learn more about any of these directives at Vue's official docs: https://v3.vuejs.org/api/directives.

<details open>
<summary>Click to Expand List</summary>

1. `v-if`, `v-else-if`, `v-else`. Elements with these tags will only render if the JS statement they hold is true. Use them when you need a simple logical choice. Avoid using them when you are making major changes to a component as it may be better to use two different components in that scenario. 

    Example:
    ```html
    <div v-if="type === 'A'">
      A
    </div>
    <div v-else-if="type === 'B'">
      B
    </div>
    <div v-else-if="type === 'C'">
      C
    </div>
    <div v-else>
      Not A/B/C
    </div>

2. `v-for` takes in an iterable data structure like an Array and will render multiple components for each element of that Array. You can call on it like this:
    ```html
    <div v-for="(fruit, index) in fruits" :key="index">
        {{ getEmojiFor(fruit) }}
    </div>
    ```
    Where `fruits` is a variable defined in `<script>`, and `fruit` and `index` are local variables defined for any component inside of this div. We have to include a unique `:key` because Vue relies on it to keep track of which specific copy is being changed if something ever gets updated (in which we usually just make it the index of the array). 

3. `v-show` is essentially the same as `v-if` except that the component will always render. If the statement after it is true, then it will show up visually. If the statement is false, then it will still be there when you go to Inspect Element, but you can't see it on the page. Use this over `v-if` if the component is large and is being constant shown and hidden, so you want to save performance by reducing the number of renders.

4. `v-on`, aka. `@event`. Whenever some action happens to a specific component, the component will call some function defined by the `v-on` directive. Example: Let's say we are making a spam ad that tells the user they won the lottery. We can do this by:
   ```html
   (in template)
   <button @click="alert('You've won! Just give me your social security number.')"> Click me </button>
   ```
   
   Essentially what happens is that whenever someone clicks on the `<button>`, the button is predefined to *emit* a "click" event to Vue. Vue recieves this message, and then looks for where this button was defined. If this button was defined to do something when a "click" event occurs, then Vue will activate that function.

   There are more than just "click" events, you can define you own events by having a component call `this.$emit('name-of-event', dataToPassWith)` in the `<script>` section. To learn more, go to the [Event Handling]() section.

    Also, `@event-name` is technically a shortcut for `v-on:event-name`, but you should always use the `@` syntax.

5. `v-bind` aka. `:data`. This directive passes variable data to components as *props*. Props are short for "properties" and are used to pass configuration data. 

   For example, let's say we have a Polygon component that draws a shape based on a number of sides passed to it. If we wanted to hardcode triangle, we would write:

    ```html
    <Polygon sides="3"></Polygon>
    ```

    However, if we want the number of sides to be based on a variable or expression, we have to write:

    ```html
    <Polygon :sides="randomInt(1, 15)"></Polygon>
    ```

    Like `v-on`, `:dataName` is a shortcut for `v-bind:dataName` and you should stick to the `:` syntax.

6. `v-model` provides a way to bind variables *bidirectionally*. With regular `v-bind`, only the parent component can change the value of the variables. So in the above example, the Polygon component cannot suddenly change from a triangle to a square by itself. However with `v-model`, variables in the parent follow any changes in the child component. This is great for forms and inputs.

    For example, say we want to get a string of the message typed in a `<textarea>`. In the parent component's `<template>`, we can do:

    ```html
    <textarea v-model="messageContent"></textarea>
    ```

    If the `messageContent` variable already has a string in it, then the textarea will display that string during render. If someone types additional characters in the textarea, the `mesageContent` variable will update to reflect those changes.
    
</details>

Directives tend to also have a bunch of modifiers that are added on like `v-directive.modifier=""`. These aren't used very often in our codebase but you can learn more about it in the offical docs linked above.

## `<script>`

Here you will probably find a lot of import statements and most importantly, the definition of the Vue component as a JavaScript object. This object's labels are essentially **options** for this Vue component and tell Vue what variables and methods are unique to this component. Note in our codebase we use *"Object"* syntax for all of these options.

*Example of script section*:
```js
export default {
    components: { TopHeader, CustomTextBox },
    props: {
        incrementBy: Integer
    },
    data() {
        return {
            count: 0
        }
    },
    methods: {
        sendSubmit() {
            this.$emit('submit', this.count);
        }
    }
}
```

Based on the official documentation, there are 6 types of options, but you really only need to know a few.

### Variable Data Options
#### **`props`**
**Details** - Constant variables that are initialized right when the component is declared and are passed to the component by the parent component it is in. Think of this like arguments to a function. If the value of the prop changes in the parent component, then Vue will rerender the component.

**Syntax** - 
```js
props: {
    propName: DataType, // eg. Number, Integer, String, Object, etc.
    propWithExtraOptions: {
        type: DataType,
        default: null, // initial value if argument is not stated
        required: true, // will throw error if argument is not stated,
        validator: ((val) => val >= 0) // an error checking function to ensure prop is valid 
    }
}
```

**Initializing props** - in the parent component, you can pass variable props by using the `v-bind:propName` or `:propName` shortcut when declaring the component.

eg.
```html
<template>
    <div>
        <Polygon sides="3" />
        <Polygon :sides="userSelectedNumberVariable" />
    </div>
</template>
```

#### **`data`**
**Details** - declare most of your variables and their initial values here. Whenever a variable here changes, Vue will see if any subcomponents depend on the variable and rerender if necessary -- this is known as making a variable *reactive*.

If you want to declare a constant value, it is best to do so under the `created` option so Vue doesn't waste resources watching the constant.

**Syntax** - note it is a function that returns an object with your variables.
```js
data() {
    return {
        inputBoxText: '',
        isLoading: true,
        numberDisplayed: randomInt(1, 6) // function is only called when component is first rendered
    }
}
```

#### **`computed`**
**Details** - if you want to calculate a value based on your other variables, you should place the calculation here to improve performance and declutter the `methods` option. Vue caches the result when called, and will only recalculate when it realizes the value changes. When you want to use computed values, you can treat it as a regular variable.

**Syntax** - 
```js
computed: {
    doubledX() {
        return this.x * 2;
    },
    pixelArea() {
        return this.width * this.height;
    }
}
```

**Using computed** -
```html
<template>
    <p>There are {{ pixelArea }} pixels remaining.</p>
</template>
```

#### **`watch`**
**Details** - tells Vue to do something whenever a reactive variable changes. 

**Syntax** -
```js
watch: {
    nameOfVariableToWatch() {
        alert('Someone changed this value!');
    },
    'use.quotes.if.variable.is.in.object'() {
        alert('Someone changed a variable deep in an object!');
    },
    specialVariableCheck(newVal, oldVal) {
        if (newVal > oldVal) {
            alert('this alert only shows up when the newVal of this variable is larger than the oldVal');
        }
    }
}
```

#### **`methods`**
**Details** - this is basically where you store all your miscellaneous functions that the component uses. 

Just note that whenever you want to use a method listed here, you must prefix it with `this.`. This is also true if you want to use a variable from `data` or `props` in a method. You must prefix it with `this.`.

**Syntax** - 
```js
methods: {
    search(term) {
        return this.list
    }
}
```
