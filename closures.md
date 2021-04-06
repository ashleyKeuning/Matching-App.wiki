# closures

## Wat zijn closures?

Een closure is een combinatie van een functie die is gebundeld aan elkaar, wat verwijst naar de omgeving omheen ("the lexical environment"). 

_Een closure geeft toegang tot de outer function’s scope van een inner function._ 

In JavaScript worden closures gemaakt elke keer dat een functie wordt gemaakt, tijdens het maken van een functie, Bij de andere codeer talen is dit dus niet mogelijk om variables buiten een functie te gebruiken binnen de functie, bij javascript kan dit dus wel met closures.

## Hoe worden closures gebruikt?

``` bash
let myName = ‘Ashley’
function printName() {
	console.log(myName)
}
printName()
```
wat de code hier nu console.log is de variabele myName en laat dus de naam 'Ashley' zien


``` bash

let myName = ‘Ashley’
function printName() {
	console.log(myName)
}

myName = ‘Alicia’
printName()
```
Wat de code hier nu console.log is de variabele myName, maar closures zorgt er voor dat het de laatste versie van de variabele in functie laat zien, ookal al is deze na en buiten de functie beschreven, dus houd het nu de variabele ``` myName = ‘Alicia’``` aan en laat het nu de naam 'Alicia' zien

nu een volgend voorbeeld:

``` bash
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}

var add5 = makeAdder(5);
var add10 = makeAdder(10);

console.log(add5(2));  // 7
console.log(add10(2)); // 12

```

In dit voorbeeld hebben we een functie makeAdder (x) gedefinieerd, waaraan één argument x moet doorgegeven worden, wat dus een nieuwe functie terug geeft. De functie die het terug geeft, heeft een argument y, en laat de som van x en y zien.

``` makeAdder``` is basically een 'functiefabriek'. Het creëert functies die een specifieke waarde aan hun argument kunnen toevoegen. In het bovenstaande voorbeeld creëert de deze 'functiefabriek' twee nieuwe functies: een die vijf toevoegt aan de argument en een die 10 toevoegt.

```add5``` en ```add10``` zijn beide closures omdat ze dezelfde definitie van het functielichaam delen, maar slaan verschillende 'lexical environment' op. In de 'lexical environment' van add5 is de ```x``` 5, terwijl in de 'lexical environment' voor add10 de ```x``` 10 is en maakt het dus een som wat in de consolke log dus de antwoord van de som retourneert.

***
### Bronnen
Web Dev Simplified. (2019, 3 december). Learn Closures In 7 Minutes. YouTube. https://www.youtube.com/watch?v=3a0I8ICR1Vg 

Closures - JavaScript | MDN. (2021, 19 februari). Developer.Mozilla.Org. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

