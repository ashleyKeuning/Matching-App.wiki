## HTML design 
**Navigatie boven:**
* ‘Training feed’ (daar gaat al jouw opgeslagen mensen en je ziet de mensen die jouw geliked hebben, een soort van feed van interacties met jouw profiel)
* Instellingen

**Navigatie onder:**
* Aanbevelingen (dagelijkse aanbevelingen ongeveer 3-5 per dag)
* Messages
* Home 
* Profiel

### Begin pagina:
Is een logo met een button “find matches”

### Home pagina:
Mensen zoeken pagina, met filters boven aan gebaseerd op jouw goals.
Zoek mensen met de gelijke doelen.
Een scroll pagina 
Extra functies: mensen liken en/of opslaan.

_### Aanbevelingen pagina: _
_Op de aanbevelingen pagina krijg je een reeks aanbevelingen (ongeveer 3-5 mensen per dag)_
_Je hebt dan 4 opties:_
_Op de profiel klikken voor nog meer informatie over deze persoon_
_‘X’ button om deze persoon te verwijderen_
_‘Message’ button om met deze persoon te chatten _
_‘3 puntjes’ button voor meer opties._
_Deze persoon op te slaan (deze persoon vind je dan terug in het hartje links boven aan)_
_Deze persoon te liken (deze persoon ziet dan dat je hem of haar heb geliked_

### Profiel:
* Naam 
* Leeftijd
* Locatie (zoveel km weg van je)
* Training goals
* Opzoek naar iemand om
* Bio (vertellen wie wat, en welke gym en alles)
* Foto’s

## CSS design
### style sheet
![stylesheet](https://github.com/ashleyKeuning/Matching-App/blob/main/Images%20voor%20Wiki/Stylesheet%20(voorlopig).png)

### wireframe
![wireframe](https://github.com/ashleyKeuning/Matching-App/blob/main/Images%20voor%20Wiki/Wireframe%20(newest).png)
 
**losse annotaties**
* De buttons/interacties hebben kleur #E86E61
* Iconen maken of zoeken voor de navigatie’s 
* Foto’s van mensen zoeken voor profielen

**Mogelijke animaties:**
* wanneer je op iemand profiel foto klikt vergroot deze
* Wanneer je iemand opslaat 
* Wanneer er een match is 



## JS design
**Training feed**
Een feed van activiteiten/interacties met jouw pagina (mensen die jouw geliked hebben)
Een lijst met mensen die je hebt opgeslagen voor een interactie later

_**Aanbevelingen pagina**_
_Een array met verschillende mensen (aanbevelingen)_

**Interacties:**
* Skippen en dan naar de volgende persoon
* Berichten, meteen naar de chat pagina 
* De persoon liken, dit kun je weer terug vinden in je ‘hartje feed’
* De persoon opslaan, dit kun je weer terug vinden in je ‘hartje feed’
* De profiel bekijken
* Op basis van de mensen die je hebt geliked is wordt er een match gemaakt *

Wanneer is er match?
1. Wanneer je dezelfde doelen en preferences heb 
2. Wanneer je deze persoon liked 
3. en deze persoon liked je terug

_Je kan natuurlijk ook iemand met iemand chatten als het geen match is _
_Met ‘meteen berichten’ optie _
