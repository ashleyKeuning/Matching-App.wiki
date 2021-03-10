## Chapter 14: The Document Object Model

You can imagine an HTML document as a nested set of boxes. Tags such as and enclose other tags, which in turn contain other tags or text.

DOM is basically een boom met veel takken, elk element heeft een parentNode die wijst naar de parent van de ‘tak’ hetzelfde geld voor de childNode dit wijst weer naar een kleinere gedeelte van een tak.
You could move anywhere in the tree using just these parent and child links. But JavaScript also gives you access to a number of additional convenience links. The firstChild and lastChild properties point to the first and last child elements or have the value null for nodes without children.

Attributes: attributen wordt gebruikt om je property in javascript dezelfde naam te geven. Om zo meer informatie over die element te geven. (Classes)

***

Bron: The Document Object Model :: Eloquent JavaScript. (z.d.). eloquentjavascript. Geraadpleegd op 10 februari 2021, van https://eloquentjavascript.net/14_dom.html 
