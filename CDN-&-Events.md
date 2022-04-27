CDN Fallback

   `<script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>`
   `<script>!window.jQuery && document.write('<script src="/js/libs/jquery-1.11.1.min.js"><\/script>')</script>`

# Monitor Events-https://stackoverflow.com/questions/10213703/how-do-i-view-events-fired-on-an-element-in-chrome-devtools

 o   You can use monitorEvents function.

  o   Just inspect your element (right mouse click → Inspect on visible element or go to Elements tab in Chrome Developer Tools and select wanted                    element) then go to Console tab and write:
        ` monitorEvents($0)`

o Now when you move mouse over this element, focus or click it, the name of the fired event will be displayed with its data.

o To stop getting this data just write this to console:
    ` unmonitorEvents($0)`
o $0 is just the last DOM element selected by Chrome Developer Tools. You can pass any other DOM object there (for example result of getElementById or querySelector).

o   You can also specify event "type" as second parameter to narrow monitored events to some predefined set. For example:
  ` monitorEvents(document.body, 'mouse')` 

### Appending HTML to an element

          ` $.each(arr, function() {appendString += "<div>" + this + "</div>" });
            $('#parent').append('<div>' + appendString + '</div>');  `

### Document Ready

      `$(function(){ Console.log(“ready”);});`

       `$(document).ready(function() { Console.log(“ready”);});`


### use “arguments” keyword in function to get arguments passed or available
   `function(){ const argList = arguments}`

### Using on

  `$(“selector”).on(“click”, myHandlerFunction);`

## Connect multiple events

   `$(“selector”).on({“click”: clickFunction,“hover: hoverFunction});`

### Custom Events

`Car.lightTurnedGreen = function(){…}`

`$(trafficLight).on(“green”, car.lightTurnedGreen);`

`$(trafficLight).trigger(“green”);`

· Custom Bindings

### declare event to run when div is visible 
`function isVisible(){ alert("works")}`

### hookup the event 
  `$('#results-table').bind('isVisible', isVisible);`

### show div and trigger custom event in callback when div is visible $('#results-table').show('slow', function(){ 
     `$(this).trigger('isVisible'); });`