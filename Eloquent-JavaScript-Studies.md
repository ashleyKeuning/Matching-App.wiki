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


