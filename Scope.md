# Scope 
Scope in JavaScript verwijst naar de huidige context van code, dat voor de toegankelijkheid van de variabelen in  JavaScript bepaalt

Er zijn 2 verschillende scopes:
Een **local** scope en een **global** scope

## Global scope 
Het betekend waar we de variabele kunnen gebruiken in de code.

De variable is een global scope om dat het gedeclareerd is in de root van de bestand.
En omdat het buiten de function is gedeclareert is het dus ook een global variable en we kunnen overal in het document gebruiken
_(dus een variabelen gedeclareerd buiten een functie is een global scope)_

``` bash
var myName = "Ashley"; //Hier zie je dat de variabele buiten de functie is gedeclareert

// de codes hier werken wel met de variabele myName

function myFunction() {

  // de codes hier werken ook met de variabele myName

}
```

## Local scope
De variable is gedeclareerd in een function, het is dan in de locale scope van deze specifieke functie  
Je kan niet de variable in de local scope console.loggen met console.log(‘number), omdat het niet in die function kan vinden.

voorbeeld 

``` bash
// de codes hier werken niet met de variabele myName

function myFunction() {
  var myName = "Ashley"; //Hier zie je dat de variabele in de functie is gedeclareert

  // de codes hier werken wel met de variabele myName

}
```

***

### bronnen

Dani Krossing. (z.d.). 16: JavaScript Scopes | Local Scope and Global Scope in JavaScript | JavaScript Tutorial | mmtuts. YouTube. https://www.youtube.com/watch?v=hTU1OSbnov8 

Rascia, T. (2021, 11 maart). Understanding Variables, Scope, and Hoisting in JavaScript. DigitalOcean. https://www.digitalocean.com/community/tutorials/understanding-variables-scope-hoisting-in-javascript 

JavaScript Scope. (z.d.). Www.W3schools.Com. Geraadpleegd op 31 maart 2021, van https://www.w3schools.com/js/js_scope.asp


