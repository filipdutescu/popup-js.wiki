# `popup-js` Documentation

This page contains all the documentation of `popup-js`, a setup guide and code examples.

### Table of Contents
1. [Get Started](https://github.com/filipdutescu/popup-js/wiki/Docs#get-started)
2. [Initialise Popup](https://github.com/filipdutescu/popup-js/wiki/Docs#initialise-popup)
3. [Optional Parameters](https://github.com/filipdutescu/popup-js/wiki/Docs#optional-parameters)
4. [Default Settings](https://github.com/filipdutescu/popup-js/wiki/Docs#default-settings)
5. [Customise](https://github.com/filipdutescu/popup-js/wiki/Docs#customise)

## Get Started
The following intructions will provided the knowledge needed to import and implement `popup-js` into your project.

This component is a `jQuery` plugin, thus needing it in order to work. You need to include `jQuery` in your `.html` head section, before importing `popup-js`. jQuery can be downloaded from their [download's page](https://jquery.com/download/) or imported from a CDN.
Either way, it needs to be included in the page as follows:
````html
<head>
	<script src="jquery-x.x.x.min.js"></script>
</head>
````
Once completed, download or get the URL of the `popup-js` files and include them in under the jQuery import.
````html
<head>
	<script src="jquery-x.x.x.min.js"></script>
	<link rel="stylesheet" type="text/css" href="popup-js.css" />
	<script src="popup-js.js"></script>
</head>
````	
To check if everything is imported properly, type into the browser console `$.fn.popup.defaults`. If it returns an object, everything is ready.

## Initialise Popup
To initialise a basic popup, there are three steps.

1. Add a block-level element which will become the popup and give it a unique identifier. For example:
````html
<div id="my-popup"></div>
````
2. Contruct the popup by calling the `.popup()` function. This can be done in a external script file or in the `.html`.
Expanding the previous code, it would look like so:
````html
<script type="text/javascript">
	$("#my-popup").popup();
</script>
````
3. To toggle the popup on, we need a trigger. This could be any element or even a method, provided the trigger calls `.togglePopup(id)`.
Using the previous code and adding a `<button>` with an `onclick` attribute, we will implement the trigger:
````html
<button onclick="togglePopup('#my-popup')">Click me</button>
````

To make the popup visible by default and non-closeable (making step 3. useless), the following can be passed as arguments, when calling `.popup()`:
````html
<script type="text/javascript">
	$("#my-popup").popup({
		hidden: false,
		controls: {
			close: false
		}
	});
</script>
````

The final result should look something like this:
````html
<div id="my-popup"></div>

<button onclick="togglePopup('#my-popup')">Open popup</button>

<script type="text/javascript">
	$("#my-popup").popup({
		hidden: false
	});
</script>
````

## Optional Parameters
_WIP_

## Default Settings 
`popup-js` has the following default settings which can be accessed and/or modify by using `$.fn.popup.defaults`:
````javascript
$.fn.popup.defaults = {
    title: "Popup Title",
    content: "Popup Content",

    hidden: true,
    header: true,
    
    theme: "modern",
    
    controls: {
        close: true
    },
    style: {
        classes: {
            main: "popup",
            hidden: "popup-hidden",
            header: "popup-header",
            body: "popup-body",
            controls: "popup-controls",
            control: "popup-ctrl",
        }
    }
};
````