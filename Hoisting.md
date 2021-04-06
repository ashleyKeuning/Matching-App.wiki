# Hoisting

## Wat is Hoisting?
Functies en variabelen zijn hoisted in JavaScript. hoisting is het gedrag in JavaScript waarbij declaraties naar het begin van een scope worden verplaatst.

Dit betekent dat een functie van een variabele kan worden gebruikt voordat ze gedeclareerd is. Met andere woorden:  een functie of een variabele kan geclareerd worden nadat ze al is gebruikt.
Dit doet JavaScript tijdens de creatie fase van de execution context.

Hoisting heeft te maken met hoe en wanneer je variables kan aanroepen en hoe ze gedeclareerd worden. Normaal declareerd je een variabele om deze te gebruiken en roep je functies aan nadat je de functie hebt geschreven, maar met hoisting kan dit dus ook andersom

dus het maakt niet uit in welke volgorde je de code schrijft in een global scope, het wordt als nog aangeroepen.

## Hoe wordt hoisting gebruikt?

### Variable hoisting

de onderstaande voorbeelden geven de zelfde uitkomsten weer.

``` bash
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element 
elem.innerHTML = x;                     // Display x in the element

var x; // Declare x
```

``` bash 
var x; // Declare x
x = 5; // Assign 5 to x

elem = document.getElementById("demo"); // Find an element 
elem.innerHTML = x;                     // Display x in the element
```

_**Hoisting is het standaardgedrag van JavaScript om alle declaraties naar de bovenkant van het huidige scope te verplaatsen**_

nog een voorbeeld
 
Variable hoisting betekend dat JavaScrip declaratie van variabelen bovenaan plaatst. 

``` bash
console.log(counter); // undefined
var counter = 1;
```
dit geeft geen error omdat het basically de volgende code uitvoert.

``` bash
var counter;

console.log(counter); // undefined
counter = 1;
```

### Function hoisting 

Net als variabelen, hoist de JavaScript-engine ook de functie declarations op. Het verplaatst de functie declarations naar de bovenkant van het script. zoals in de voorbeeld hieronder:

``` bash
let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);

function add(a, b){
return a + b;
```

In dit voorbeeld hebben we de functie ```add ()``` aangeroepen voordat we deze definieerden. 
De bovenstaande code is het zelfde aan het volgende:

``` bash
function add(a, b){
    return a + b;
}

let x = 20,
    y = 10;

let result = add(x,y);
console.log(result);
```

Tijdens de creatie fase van de uitvoeringscontext plaatst de JavaScript-engine de functiedeclaratie ```add ()``` in de zogenaamde 'heap memory'. De JavaScript-engine maakt een object van het type ```Function``` en een functieverwijzing genaamd ```add``` die verwijst naar het functieobject.





***

### Bronnen
5-Minute Web Dev. (2018, 29 januari). Hoisting in JavaScript Explained in (About) 5 Minutes. YouTube. https://www.youtube.com/watch?v=AplVrrwY1TI 

Hoisting - Woordenlijst | MDN. (2021, 6 april). Developer.Mozilla.Org. https://developer.mozilla.org/nl/docs/Glossary/Hoisting#technisch_voorbeeld

JavaScript Hoisting. (z.d.). Www.W3schools.Com. Geraadpleegd op 6 april 2021, van https://www.w3schools.com/js/js_hoisting.asp

JavaScript Hoisting Explained By Examples. (2020, 30 april). JavaScript Tutorial. https://www.javascripttutorial.net/javascript-hoisting/



