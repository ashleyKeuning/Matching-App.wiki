## Chapter 4: Datastructures: Objects and Arrays

Arrays: een array is een dataset die de mogelijkheid geeft om meerdere waarden in variabele te zetten.
De eerste index van een array is 0 en niet .
`lijstVariabelen = [0,1,2,3,4];’
‘Console.log(lijstVariabelen[2]);’

Properties: properties zijn eigenschappen van waardes in javascript. Met uitzondering van ‘Null’ en ‘undefined’
Properties verkrijg via 2 manieren:
waarde[x] (dus met []): bekijkt de expression van x en gebruikt de waarde x als property naam (als waarde property gelijk aan ‘x’.)
waarde.x (dus met een punt): met een punt zoek je naar de naam van de waarde. (het is de letterlijke waarde/naam)

Methodes: string en arrays waarden gebruiken andere properties die andere functies uitvoeren.
Elke string heeft een toUpperCase property, wanneer deze wordt geroepen, stuurt het een kopie terug van de string. toLowerCase doet het tegenovergestelde.

Methodes om arrays te manipuleren:
‘nameVariable.push(waarde)’ > om ‘waarde’ nog in de array te zetten.
`Console.log (nameVariable.pop())’> verwijderd een waarde in de array.

Objects: de waarde van objects zijn groepen van properties, wanneer je meerdere informatie van data wilt opslaan.
Create an object by using braces as an expression
let day1 = {
squirrel: false,
events: ["work", "touched tree", "pizza", "running"]
};
In de braces is een lijst met properties.

Mutability: waardes in een string, numbers and booleans kunnen nooit veranderd worden maar waardes in een object wel. Een specifieke string value kan nooit veranderen.
With objects, there is a difference between having two references to the same object and having two different objects that contain the same properties.

## Chapter 13: Javascript and the browser

Networks and the internet: network protocol is een communicatie stijl over een netwerk, pc maakt gebruik van bits (emails, files etc.) om bits naar andere pc te versuren.
HTTP (hypertext transfer protocol: wordt gebruikt om benoemde onderdelen te vinden (websites).

TCP (transmission control protocol) is een protocol die er voor zorgt dat alle verstuurde bits naar de juiste plek en in de juiste volgorde komt, een communicatie tussen meerdere devices die geconnect zijn aan het internet.

Je connecten met het internet, krijg je een IP adres.

The web: WWW (world wide web) is een set van protocolen en formats dat er voor zorgt dat wij toegang krijgen tot websites.

The first part tells us that this URL uses the HTTP protocol (as opposed to, for example, encrypted HTTP, which would be https://). Then comes the part that identifies which server we are requesting the document from. Last is a path string that identifies the specific document (or resource) we are interested in.

HTML (hypertext markup language) is a document format for creating webpages. It contains texts, using tags to give structure

## Chapter 14: The Document Object Model

You can imagine an HTML document as a nested set of boxes. Tags such as and enclose other tags, which in turn contain other tags or text.

DOM is basically een boom met veel takken, elk element heeft een parentNode die wijst naar de parent van de ‘tak’ hetzelfde geld voor de childNode dit wijst weer naar een kleinere gedeelte van een tak.
You could move anywhere in the tree using just these parent and child links. But JavaScript also gives you access to a number of additional convenience links. The firstChild and lastChild properties point to the first and last child elements or have the value null for nodes without children.

Attributes: attributen wordt gebruikt om je property in javascript dezelfde naam te geven. Om zo meer informatie over die element te geven. (Classes)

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


##  Chapter 18: HTTP and Forms
HTTP staat voor hyperText Transfer Protocol, een systeem waarmee data wordt opgevraagd van het web, javascript heeft toegang tot dit systeem en kan er data mee ophalen.

Informatie wordt verstuurd door een client, dat heet een request

_get_= requesting specific data
_delete_= deleting specific data
_put_= create or replace specific data
_post_= send specific data

**Fetch**
Fetch is een interface waarmee browser javascript request kan worden gemaakt.

**HTTP sandboxing**
Browsers beschermen ons door scripts niet toe te staan http requests te maken naar andere domeinen, maar soms heb je dit nodig 
Communicatie tussen client en server-side javascript kan door remote procedure. 

**Security en https** 
Om data veiliger te maken is er een https protocol, S staat voor security.


