# hoisting
hoisting heeft te maken met hoe javascript omgaat met de variabelen die je declareert in je program, variabelen die gedeclareerd worden met het var variable en functies, (let in en const wordt anders gebruikt in hijsen)
een variabele "assignement" zonder een declaratie creëert de variabele in een global scope 

dus het maakt niet uit in welke volgorde je de code schrijft in een global scope, het wordt als nog aangeroepen.

een variabele en functie declaraties worden naar de top van hun 'tier gehoest, hierdoor kunnen we toegang tot een variabele voordat deze in de code wordt gedeclareerd 

***
bron: 5-Minute Web Dev. (2018, 29 januari). Hoisting in JavaScript Explained in (About) 5 Minutes. YouTube. https://www.youtube.com/watch?v=AplVrrwY1TI 