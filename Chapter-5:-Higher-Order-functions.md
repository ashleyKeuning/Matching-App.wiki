# Chapter 5: Higher Order functions
Als je script groter wordt dan wordt het ook complexer, de programmeur wordt verward, waardoor er fouten worden gemaakt en er bugs ontstaan, het is dus beter om je code zo kort mogelijk en overzichtelijk te houden.

## abstractions

Abstraction verbergen details and geven ons de mogelijkheid om op een hoger niveau over een probleem te praten, je moet dan wel de kennis hebben voor die termen om het te snappen.

## Higher order functions

Higher order functie zijn functies die werken op andere functies
functies die een nieuwe functie maakt
Functies die andere functies veranderen 
Functie schrijven die een nieuw soort control flow creëert 

## Filtering arrays 

De onderstaande functie zorgt ervoor om elementen uit een array te verwijderen die niet voldoen aan de filter eisen

``` bash 
function filter(array, test) {
  let passed = [];
  for (let element of array) {
    if (test(element)) {
      passed.push(element);
    }
  }
  return passed;
}

console.log(filter(SCRIPTS, script => script.living));
// → [{name: "Adlam", …}, …]
```


***

bron: JavaScript and the Browser :: Eloquent JavaScript. (z.d.). eloquentjavascript. Geraadpleegd op 10 februari 2021, van https://eloquentjavascript.net/13_browser.html

