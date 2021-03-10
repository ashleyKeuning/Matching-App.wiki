## Chapter 15: Handling events
### Event handlers
Met eventListeners kan je aan iets een opdracht geven, met een trigger, bijvoorbeeld een muis click of een hover over een bepaald ‘object’ en dan wordt dit aangeroepen en wordt de actie uitgevoerd (in je javascript)
Je voegt evenListeners toe aan een hele browser of een dom element en alles wat aan die dom element is geconnect wordt dan aangeroepen. 

Event object, houd nodig informatie over de event, om bijvoorbeeld een default actie te stoppen door ‘preventDefault’ te gebruiken, maar dit wordt afgeraden te gebruiken.

The DOM node where a key event originates depends on the element that has focus when the key is pressed. 

To get precise information about the place where a mouse event happened, you can look at its clientX and clientY properties, which contain the event’s coordinates (in pixels) relative to the top-left corner of the window, or pageX and pageY, which are relative to the top-left corner of the whole document 

**Er zijn verschillende events:**
- Mouse clicks, doubleClicks
- MouseMotion, mouseOver, mouseMove, mouseDown
- Note that the "mousemove" handler is registered on the whole window. Even if the mouse goes outside of the bar during resizing, as long as the button is held we still want to update its size.

_Touch events_
- When a finger starts touching the screen, you get a "touchstart" event. 
- When it is moved while touching, "touchmove" events fire. 
- when it stops touching the screen, you’ll see a "touchend" event.
(Bij een touchscreen device)

_Scroll events_
Giving an element a position of fixed acts much like an absolute position but also prevents it from scrolling along with the rest of the document.

_Focus events_ 
When an element gains focus, the browser fires a "focus" event on it. When it loses focus, the element gets a "blur" event.

_overige events_ 
- Load events
- Event loop
- Timers 


***

Bron: Handling Events :: Eloquent JavaScript. (z.d.). eloquentjavascript. Geraadpleegd op 17 februari 2021, van https://eloquentjavascript.net/15_event.html

