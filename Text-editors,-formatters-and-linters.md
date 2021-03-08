## text editors 

### Ik heb mijn text editor ingesteld naar mijn voorkeuren.

Dit is de oude versie van mijn text editor
![Old version of my text editor](https://github.com/ashleyKeuning/Matching-App/blob/main/Images%20voor%20Wiki/texteditor%20old.png)

Dit is de nieuwe versie van mijn text editor, ik heb de thema Tokyo night geïnstalleerd en toegepast, daarnaast heb ik ook die iconen van de sidebar veranderd zodat het voor mij wat overzichtelijker is en leuker maakt.
![New version of my text editor](https://github.com/ashleyKeuning/Matching-App/blob/main/Images%20voor%20Wiki/texteditor%20new.png)
![New sidebar of text editor](https://github.com/ashleyKeuning/Matching-App/blob/main/Images%20voor%20Wiki/texteditor%20new%20side.png)

dit zijn de andere veranderingen die ik in mijn text editor heb gedaan.
- ik heb de font veranderd naar Avenir
- ik heb de font-grootte veranderd naar 12
![settings changes](https://github.com/ashleyKeuning/Matching-App/blob/main/Images%20voor%20Wiki/texteditor%20settings.png)


Als laatst heb ik wat kleur in mijn terminal geïmplementeerd, door 
```bash
export PS1="\[\033[36m\]\u\[\033[m\]@\[\033[32m\]\h:\[\033[33;1m\]\w\[\033[m\]\$ "
export CLICOLOR=1
export LSCOLORS=ExFxBxDxCxegedabagacad
alias ls='ls -GFh' 
```
in de terminal in de nano .bash_profile te typen 

![terminal view changes](https://github.com/ashleyKeuning/Matching-App/blob/main/Images%20voor%20Wiki/terminal%20changes.png)

## Linters 

ik heb _**eslint**_ gedownload
en heb daarbij deze tutorial gevold https://www.youtube.com/watch?v=clzTwZgMlqE en heb deze website bezocht en gelezen https://eslint.org 

#### over Eslint 
Eslint analyseert je code en vind errors, die je terug ziet in je text editor en terminal, wanneer ```Npm run lint``` in je terminal typt , laat de terminal alle fout codes zien en wanneer je ``` Npm run lint —fix ```typt kan Eslint met behulp van _Prettier_ kleine vanzelf problemen fixen. Je kan je eigen regels maken, dit kun je doen met je package-lock-json bestand.
 
#### Mijn ervaring
Ik had vrij weinig problemen met het installeren van Eslint en had het ook snel gedaan. Ik heb een goede ervaring met het gebruik van Eslint, alleen soms detecteert het errors dat eigenlijk geen errors zijn je Javascript, omdat er bijvoorbeeld een value unused is, maar verder is het een fijne linter om te gebruiken.

![text editor met ESlint](https://github.com/ashleyKeuning/Matching-App/blob/main/Images%20voor%20Wiki/texteditor%20met%20eslint.png)
dit is hoe mijn text editor er uitziet met Eilint

## Formatters 
Ik heb prettier gedownload als devdependencie op mijn laptop. Ik heb de complete setup van _ESLint + Prettier + VS Code — The Perfect Setup_ van  Wesbos geïnstalleerd en heb deze tutorial gevolgd https://www.youtube.com/watch?v=lHAeK8t94as en heb deze website bekeken en gelezen https://prettier.io 

#### over prettier 
Prettier is een code formatter dat er voor zorgt dat je code netjes en georganiseerd blijft, dit gebeurt automatisch wanneer je de pagina opslaat, samen met ESlint spoort het foutmeldingen op in je code en kan je het met ``` Npm run lint —fix ``` de kleine probelemen fixen.

#### mijn ervaring 
Ik vind prettier een fijne formatter om te gebruiken, ik maak soms zelf een chaos van mijn code wanneer ik bezig ben.
