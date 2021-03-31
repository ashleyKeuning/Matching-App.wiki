# context 

# Wat is context?
Als je veel JS-frameworks ("A JavaScript framework is an application framework written in JavaScript") gebruikt is het handig om ```this``` dit als een soort snelkoppeling of een referentie te gebruiken. 
```this``` is gerelateerd naar een object dat er op dat moment wordt uitgevoerd het in een context.

Wanneer een JavaScript-keyword ```this``` wordt gebruikt, verwijst de context het naar een object waartoe de functie behoort,  wat op dat moment wordt uigevoerd, de execution context ("Execution Context is the management of what is currently running").

Bijvoorbeeld:
als je binnen een functie het volgende zou zeggen: ```this.bioText```, wordt er verwezen naar de variabele feedbackCommentaar, die hoort bij het object waartoe die functie behoort.


```this.bioText```

### global context 
Buiten elke functie in een "global execution context" verwijst dit naar de globale context.

# Hoe word context gebruikt?

``` bash
function show() { 
console.log(this);
show();
```

``` bash
let dog = {
 sound: ‘woof’
 talk: function() {
 console.log(this.sound)
 }
}
dog.talk()
```

_Bij het aanroepen van een functie met behulp van een "punt notatie" zoals in het laatste voorbeeld hierboven, verwijst ‘dit’ naar alles aan de linkerkant van de punt._


## Explicit binding
We de macht hebben om het object dat we een specifieke functie willen noemen, expliciet te definiëren. Er zijn een paar voorgedefinieerde methoden die het gedrag van ‘dit’ veranderen, u kunt deze methoden onthouden met de afkorting "call" "apply" en "bind"

### **Call methode**

de call methode gebruik je wanneer je een functie wilt aanroepen en deze een specifiek object wilt geven om aan ```this``` toe te wijzen. 

``` bash
var sayName = () ={
 console.log(‘My name is ’ + this.name);
});
var stacey = {
name: ‘Ashley’, 
age: 18
};
```

wanneer de call opdracht geven aan de sayName functie, wordt dat als volgende gedaan

``` bash
sayName.call(stacey)
```

de uitkomst is dan **"my name is Ashley"**

### **Apply methode**

De apply-methode werkt op een vergelijkbare manier als ‘call’, maar we kunnen een verzameling of reeks argumenten doorgeven.
de code hieronder functioneert als volgt:
de functie neemt een array als argument op en retourneert ‘Ik ken JavaScript, Ruby en Python’.

``` bash
var sayName = function(lang1, lang2, lang3) {
 console.log(‘I know ’ + lang1 + ‘ , ’+  lang2 + ‘ and  ’+ lang3‘.’);
};
var languages = [‘JavaScript’, ‘Ruby’, ‘Python’]
sayName.apply(languages)
```

### **Bind methode**

de bind methode retourneert een nieuwe functie die we later weer kunnen aanroepen, in plaats van de oorspronkelijke functie aan te roepen. Als we de functie later noemen, is het nog steeds "gebonden" aan het object dat we als argument hebben doorgegeven.


***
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

***

### bronnen
Witkowski, M. (2020, 16 januari). The many faces of `this` in javascript - Pragmatists. Medium. https://blog.pragmatists.com/the-many-faces-of-this-in-javascript-5f8be40df52e

Wikipedia contributors. (2020, 3 april). JavaScript framework. Wikipedia. https://en.wikipedia.org/wiki/JavaScript_framework 

Cunningham, L. (2020, 12 november). Understanding Context in JS - The Startup. Medium. https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75
