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