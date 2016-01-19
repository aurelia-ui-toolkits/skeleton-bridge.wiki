The "orange box" is a shorthand for the skeleton bridge **infrastructure and utilities** as shown **[here](https://github.com/aurelia-ui-toolkits/skeleton-bridge/wiki/Informal-definition-of-the-bridge-structure-and-development-process#skeleton-bridge-subject-of-this-article-is-defined-by-the-image-2-below)**

* * *

Term **infrastructure and utilities** refers to the collection of services used to: 

### 1. Implement the bridge's "catalog application" basic user interface 

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12425774/64186088-bea4-11e5-8483-7852a1fb2392.png"></img>
 <br><br>
Image 1
</p>

Since all these UI elements need to available **before** creating any control wrappers (like wrappers for the KendoUI controls that are then subsequently used in the **[KendoUI catalog app](http://aurelia-ui-toolkits.github.io/demo-kendo)**, we need to create the initial set of controls as **Aurelia UI components**. We will consider them to be "Aurelia native controls" for the purpose of the skeleton bridge. Because of the existing precedent, where Aurelia Navigation Skeleton already uses Bootstrap navbar I propose  that we use  Bootstrap UI wrapped controls. 

As the image 1 suggests we need:

1. Main menu bar: http://getbootstrap.com/components/#navbar)**
2. Auxiliary menu bars: http://getbootstrap.com/components/#btn-dropdowns)**
3. Button: http://getbootstrap.com/javascript/#buttons
4. Tabs: http://getbootstrap.com/javascript/#tabs
5. Collapse (accordion): http://getbootstrap.com/javascript/#collapse-example-accordion

These should be implemented as a built-in part of the skeleton bridge to avoid nesting of bridges.

***

### 2. Implement the bridge's "catalog application" online help system

<p align=center>
  <img src="https://cloud.githubusercontent.com/assets/2712405/12426062/c255719e-bea5-11e5-8aee-a741d665071c.png"></img>
 <br><br>
Image 2 
</p>

The online help system is a reference to the content of **[this folder]*https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/tree/master/sample/src/help)** used in **[KendoUI bridge](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin)**

In this task we need to remove the dependency of the **[doc.js class](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/sample/src/help/doc.js)** on **[KendoUI panelbar](http://demos.telerik.com/kendo-ui/panelbar/index)** - by replacing it with the accordeon discussed in "catalog application" basic user interface, above.
***
 
### 3. Utilize [plugin builder](https://github.com/aurelia-ui-toolkits/plugin-builder)

At the moment, KendoUI bridge and Materialize bridges use the plugin builder as shown **[here](https://github.com/aurelia-ui-toolkits/aurelia-kendoui-plugin/blob/master/src/index.js)** - in the form that is not sufficiently "general" to be a part of this skeleton bridge component.

I am also not aware of Jeroen's specific plans for the "real implementation" of the plugin builder, its configurability and interaction with the wrappers - leaving the this part of the article to Jeroen