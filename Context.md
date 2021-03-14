# context 

Als je veel JS-frameworks ("A JavaScript framework is an application framework written in JavaScript") gebruikt is het handig om `this` dit als een soort snelkoppeling of een referentie te gebruiken. Het verwijst naar objecten, variabelen en we gebruiken het in een context.

### global context 
Buiten elke functie in een "global execution context" verwijst dit naar de globale context.

### function context 

Context in JavaScript is gerelateerd aan objecten. Het verwijst naar het object binnen de functie die wordt uitgevoerd en dit verwijst naar het object waarin de functie wordt uitgevoerd.

`this` wordt bepaald door hoe een functie wordt aangeroepen. Ik heb het laten in de onderstaande voorbeeld hebt laten zien 

Wanneer een functie wordt aangeroepen als een methode van een object, wordt dit ingesteld op het object waarop de methode wordt aangeroepen. 
met dit:

`True` — "We are still in a global context."

`False` — "Function is called as a method of an object."

`True` — "Function is called as a method of an object."

`False` — "Function is called as a method of object y_obj, so this is its context."


dit wordt dan in de console.log weergegeven

```bash
var a = 20;

function gx () {
    return this;
}

function fx () {
    return this.a;
}

function fy () {
    return window.a;
}

console.log(gx() === window);
// => True
console.log(fx());
// => 20
console.log(fy());
// => 20
```

### Call, apply, bind 
De" bindmethod" stelt de context permanent in op de opgegeven waarde.
Na het gebruik van bind, kan je het niet meer veranderen, zelfs door het aanroepen van "call, apply of bind".

`Undefined` — "There is no a variable in document object."

`Undefined` — "There is no a variable in document object. In this situation, call can’t change the context. "

``` 
bash
console.log(bound()); 
// => undefined
console.log(bound.call(window)); 
// => undefined
``` 
***

bron: Witkowski, M. (2020, 16 januari). The many faces of `this` in javascript - Pragmatists. Medium. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e


Wikipedia contributors. (2020, 3 april). JavaScript framework. Wikipedia. https://en.wikipedia.org/wiki/JavaScript_framework 
