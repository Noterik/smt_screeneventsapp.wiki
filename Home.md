# Screen events

This example demonstrates how one can attach events to HTML elements on the screens.

Using the method setContent, one adds an HTML content to the screen wrapped in a given DIV with ID.
The method definition is setContent("divID", "HTML content")

To bind an event to an element on the screen one can use the setDiv method. This method takes as arguments the ID of the HTML element, the bind event, the callback method when the event occurs and the class instance that holds the callback.

Here are couple of examples:
setDiv("testID","bind:mousedown", "onMouseClick", this);
setDiv("testinput", "bind:change", "onInputChange", this);

