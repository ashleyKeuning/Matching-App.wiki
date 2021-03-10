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

***

bron:
Data Structures: Objects and Arrays :: Eloquent JavaScript. (z.d.). eloquentjavascript. Geraadpleegd op 10 februari 2021, van  https://eloquentjavascript.net/04_data.html 
