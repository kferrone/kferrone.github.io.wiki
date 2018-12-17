# Components Collection

Components are the backbone of VueJS. Each component provides a custom HTML tag to use in a View. From the top level of the project components are located under `./collections/_components/*`. Each component is a directory with the unique slug name of the component and three files with the same name but with the following extensions: `*.coffee`, `*.html`, `*.sass`. 

## Get Started

Example structure with a component called `my-widget`:

```
 - collections/_components/
	- my-widget/
		- my-widget.html
		- my-widget.coffee
		- my-widget.sass
```

As these are just a bunch of jekyll collections, there are some caveats and things to note and some templates to use. 

 - all files must start with jekyll front matter like so:
 
 ```
 ---
 ---
 ```
 
## Structure
 
Make sure you know which mustache your using, Jekyll or Vue. They both use `{{ someVar }}`. 
 
 Jekyll is by default like so:
 
  `my-widget.html`
 
 ```html
 ---
 jekyllVar: hello
 ---
 <p>{{ jekyllVar }}</p>
 <slot></slot>
 ```
 
 If Vue is what you desire than make sure the html is wrapped with raw. A weird caveat to note is the raw tags don't like extra space in your html. Here is a template to use for the HTML of a Vue component: 
 
 
 `my-widget.html`
 
 ```html
 ---
 jekyllVar: hello
 ---
 {% raw %}
 <h3>{{ title }}</h3>
 <p>{{ vuejsVar }}</p>
 <slot></slot>
 {% endraw %}
 ```
 
## Functionality 

use the Coffeescript template below for the components functionality:
 
 `my-widget.coffee`
 
```coffeescript
---
---
Vue.component('my-widget',
    template: '#my-widget'
    props:
        id: String
        title: String
    data: ->
        vuejsVar: 'hello'
    computed:
        compTest: ->
            window.title
)
```
 
## Styling

get ready to style with some sass

 `my-widget.sass`
 
 ```sass
 ---
 ---
 .my-widget
 ```
 
## Implementation
 
 When you're ready to use your fancy new component, head over to some good spot to use it and you'll have a tag like so:
 
 ```html
 <my-widget id='cool-thing' title='Whoa! A custom component.'>
 	<p>Nested stuff</p>
 </my-widget>
 ```
## Behind the Scenes

Jekyll is building the files into three different places depending on the file type. 

*Coffeescript:*

Built into `./assets/modules/index.js` and wrapped in an `IIFE`. 

*HTML*

Content of components html file is generated into the header and wrapped in a `div` like so:

```html
<script type="text/x-template" id="my-widget">
	<div class="my-widget">
		<h3>{{ title }}</h3>
		<p>{{ vuejsVar }}</p>
		<slot></slot>
	</div>
</script
```

*SASS*

Built into `./assets/css/styles.scss`. 