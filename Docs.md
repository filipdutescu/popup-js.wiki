# `popup-js` Documentation

This page contains all the documentation of `popup-js`, a setup guide and code examples.

A demo can be found [here](https://codepen.io/filipdutescu/pen/BMWBPO).
****
### Table of Contents

1. [Get Started](https://github.com/filipdutescu/popup-js/wiki/Docs#get-started)
2. [Initialise Popup](https://github.com/filipdutescu/popup-js/wiki/Docs#initialise-popup)
3. [Optional Parameters](https://github.com/filipdutescu/popup-js/wiki/Docs#optional-parameters)
4. [Default Settings](https://github.com/filipdutescu/popup-js/wiki/Docs#default-settings)
5. [Customise](https://github.com/filipdutescu/popup-js/wiki/Docs#customise)
---
## Get Started

The following intructions will provided the knowledge needed to import and implement `popup-js` into your project.

This component is a `jQuery` plugin, thus needing it in order to work. You need to include `jQuery` (min. version: 3.3.1) in your `.html` head section, before importing `popup-js`. jQuery can be downloaded from their [download's page](https://jquery.com/download/) or imported from a CDN.
Either way, it needs to be included in the page as follows:
````html
...
<head>
	<script src="jquery-x.x.x.min.js"></script>
</head>
...
````
Once completed, download or get the URL of the `popup-js` files and include them in under the jQuery import.
````html
...
<head>
	<script src="jquery-x.x.x.min.js"></script>
	<link rel="stylesheet" type="text/css" href="popup-js.css" />
	<script src="popup-js.js"></script>
</head>
...
````	
To check if everything is imported properly, type into the browser console `$.fn.popup.defaults`. If it returns an object, everything is ready.

## Initialise Popup

To initialise a basic popup, there are two steps.

1. Construct the popup by calling the `.popup()` function. This can be done in a external script file or in the `.html`.
Expanding the previous code, it would look like so:
````html
...
<script type="text/javascript">
	let myPopup = $().popup();
</script>
...
````
In order for the popup to contain actual content, `.popup(...)` needs to have the following parameters:
````html
...
<script type="text/javascript">
	let myPopup = $().popup({ title: "My title", content: "My content"});
</script>
...
````
2. To open the popup, we need a trigger. This could be any element or even a method, provided the trigger calls `.openPopup()` on the variable created before.
Using the previous code and adding a `<button>` with an `onclick` attribute, we will implement the trigger:
````html
...
<button onclick="myPopup.openPopup()">Click me</button>
...
````
---
To make the popup visible by default and non-closeable, the following can be passed as arguments, when calling `.popup()`:
````html
...
<script type="text/javascript">
	let myPopup = $().popup({
                title: "My title", 
                content: "My content",
		hidden: false,
		controls: {
			close: false
		}
	});
</script>
...
````
---
The final result should look something like this:
````html
...
<button onclick="myPopup.openPopup()">Open popup</button>

<script type="text/javascript">
	let myPopup = $().popup({
		hidden: false
	});
</script>
...
````
## Optional Parameters

As shown in the previous section, `popup-js` offers out-of-the-box customising options, through the parameters of the `.popup(...)` function. All of those parameters are optional, with their default values available at _[Default Settings](https://github.com/filipdutescu/popup-js/wiki/Docs#default-settings)_.
****
**The two main parameters** you will _almost_ always use are `title: "..."` and `content: "..."`. They do what you would assume, set the title and content of the popup respectively. They receive `string` type values, so raw HTML can be sent and will be rendered with no problem. For example:
````html
...
<script type="text/javascript">
	let myPopup = $().popup({
                title: "<h3>My title</h3>", 
                content: "<div class='content'>My content is <span style='font-style: italics;'>sooo</span> interesting.</div>"
	});
</script>
...
````
---
Another parameter you may run into occasionally is `hidden: ...`. This parameter is a boolean value (by default `true`), which tells the popup wether or not it should display by default.
````html
<script type="text/javascript">
	let myPopup = $().popup({
		hidden: false
	});
</script>
````
The `controls: { ... }` parameter contains definitions for which popup controls should appear, such as the `close: ...` control (default is `true`), usually used with `hidden: ...`.
````html
...
<script type="text/javascript">
	let myPopup = $().popup({
		hidden: false,
		controls: {
			close: false
		}
	});
</script>
...
````
Currently, `controls: { ... }` contains the following items:
````javascript
controls: {
        close: true
    }
````
---
`header: ...` is another paramater that is a boolean value (default is `true`) which dictates wether or not the popup should have a header. Setting the value to `false` renders `title: ...` useless.
````html
<script type="text/javascript">
	let myPopup = $().popup({
		title: "This won't show up",
                header: false
	});
</script>
````
---
`popup-js` has a support for themes, which can be either different stylings or layouts (such as the _"modern"_ and _"classic"_ layouts). Layouts can be changed using the `layout: ...` parameter. For example, if you wanted the close button to be in the lower part of the popup, the _"classic"_ layout does that for you.
````html
<script type="text/javascript">
	let myPopup = $().popup({
		layout: "classic"
	});
</script>
````
Currently supported layouts are: `_"modern"_`, `_"classic"_`.
For different styles, change the default `.css` classes, as shown in [Default Settings](https://github.com/filipdutescu/popup-js/wiki/Docs#default-settings).

## Default Settings 

`popup-js` has the following default settings which can be accessed and/or modify by using `$.fn.popup.defaults`:
````javascript
$.fn.popup.defaults = {
    title: "Popup Title",
    content: "Popup Content",

    hidden: true,
    header: true,
    
    layout: "modern",
    
    controls: {
        close: true
    },
    style: {
        classes: {
            main: "pu_popup",
            hidden: "pu_popup-hidden",
            header: "pu_popup-header",
            body: "pu_popup-body",
            controls: "pu_popup-controls",
            control: "pu_popup-ctrl",
        }
    }
};
````

## Customise

Basic customisation is dealt with in section [Optional Parameters](https://github.com/filipdutescu/popup-js/wiki/Docs#optional-parameters). This covers how to customise `css` and the [default settings](https://github.com/filipdutescu/popup-js/wiki/Docs#default-settings) of `popup-js`.
****
All of the `popup-js` classes can be found in `$.fn.popup.defaults.styles.classes`. Here is the list of classes:
````javascript
classes: {
            main: "pu_popup", // class of the main element, the one which calls .popup()
            hidden: "pu_popup-hidden", // class for styling hidden popups
            header: "pu_popup-header", // class for popup header section
            body: "pu_popup-body", // class for the popup body section
            controls: "pu_popup-controls", // class for the popup controls section
            control: "pu_popup-ctrl", // class for individual popup controls
        }
````
If you wanted to change any of those classes and/or default settings, you can do so by accessing the setting and giving it a new value, as such:
````javascript
$.fn.popup.defaults.hidden = false;
$.fn.popup.defaults.header = false;

$.fn.popup.defaults.styles.classes.body = "my-special-class";
````
#### Overwriting the default settings means losing them for _all_ popups!