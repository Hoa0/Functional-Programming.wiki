# Wat is functioneel programmeren?
Functioneel programmeren is een programmeerparadigma waarbij onveranderbaar heiden (Immutability) en staatloosheid begrippen worden gebruikt. Het paradigma volgt het declaratieve patroon dat zich richt op wat je van de computer wilt, zonder te specificeren hoe het programma het resultaat moet bereiken. Het belangrijkste onderdeel in FP is het schrijven van functies. Je gaat dan functies schrijven die gegevens opnemen als “invoer”, vervolgens worden deze gegevens berekend en geretourneerd door een functie als “uitvoer”. De voordelen hiervan zijn is dat je code structuur leesbaar, herbruikbaar en draagbaar zijn.

## Pure functies
In FP wordt er onderscheid gemaakt tussen pure en onzuivere functies. 

Bij Pure functies moeten de volgende eigenschappen aan voldoen:
-	Referentiele transparantie: hierbij geeft de functie altijd dezelfde retourwaarde voor dezelfde argumenten terug. Dit houdt in dat de functie niet afhankelijk kan zijn van een veranderlijke toestand.
-	Bijwerkingen vrij (side-effect free): In deze functie kan je geen bijwerkingen veroorzaken. Dit zorgt ervoor dat je minder fouten kan maken, doordat je het niet zomaar kan wijzigen of het opnieuw toewijzen aan een variabelen.

### Voorbeeld: pure functie
In dit voorbeeld zie je dat de retourwaarde altijd dezelfde uitvoer voor dezelfde invoer teruggeeft. Hierdoor veroorzaak je geen bijwerkingen.
```JavaScript
function multiply(a, b) {
return a * b;
}
```
#### Voordelen van pure functies
-	Makkelijk om te debuggen, omdat ze niet afhankelijk zijn van een opnieuw toegewezen variabelen.
-	De retourwaarde kan in de cache of in het “geheugen” worden opgeslagen. Hierdoor kan je de code hergebruiken.
-	Ze zijn gemakkelijker te testen omdat er geen afhankelijkheden zijn (zoals logging, Ajax, database, enz.) 

### Voorbeeld: onzuivere functies
De functie “canRide” is afhankelijk van de gedefinieerde “heightRequirement” variabelen.
Een gedefinieerde variabele maakt een functie niet gelijk onzuiver. Maar veranderlijke variabelen wel, doordat je het opnieuw kan toewijzen. Zoals in regel 1, zie je dat “heightRequirement” met let is gedeclareerd. De vermenigvuldigingsfunctie is onzuiver omdat het een bijwerking (side-effect) veroorzaakt door in te loggen op de console.
```JavaScript
// regel 1: variabele heightRequirement is gedefineerd met "let"
let heightRequirement = 46;

// Onzuiver (Impure) omdat het afhankelijk is van een veranderlijke (opnieuw toewijsbare) variabele.
function canRide(height) {
  return height >= heightRequirement;
}

// Onzuiver omdat het een bijwerking veroorzaakt door in te loggen op de console.
function multiply(a, b) {
  console.log('Arguments: ', a, b);
  return a * b;
}
```

#### Oplossing (pure functies ervan maken)
Een gedefinieerde variabele maakt een functie niet gelijk onzuiver, doordat je de code kan herschrijven. Zoals in het volgende voorbeeld wordt gedaan, de “heightRequirement” variabele is nu gedeclareerd met ‘const’. 
-	‘const’ hiermee kan je een variabele niet opnieuw worden toegewezen. Wanneer dit wel gebeurt, zal er een foutmelding optreden tijdens het runnen van je programma.

```JavaScript
const heightRequirement = 46;

function canRide(height) {
  return height >= heightRequirement;
}
```

In de onderstaande lijst bevat verschillende ingebouwde functies in JS die onzuiver zijn. Hierdoor zal je code nooit helemaal uit pure functies bestaan, Wel wordt er aangeraden dat 80% van je code uit pure functies moet zijn.
-	Console.log
-	Element.addEvenListener
-	Math.random
-	Date.now
-	$.ajax (waar $ == de Ajax-bibliotheek van uw keuze)

Onzuiver functie code:
-	Als een functie geen retourwaarde heeft is het een “No-op” of het veroorzaakt een bijwerking.
-	Als een functie ongeldig is, doordat het geen retourwaarde heeft.
-	Wanneer je een functie aanroept en geen gebruik maakt van de retourwaarde.

#### Oplossing voor gemuteerde code
Wanneer je een variabele gedeclareerd hebt met “const”, is het mogelijk dat het object gemuteerd kan worden.
-	JavaScript biedt de ” Object.freeze-methode” om te voorkomen dat een object wordt gemuteerd.

```JavaScript
'use strict';

// CASE: The object is immutable and the variable cannot be reassigned. This is what we want!!!!!!!!
const o4 = Object.freeze({ foo: 'never going to change me' });

// Cannot mutate the object
// o4.foo = 'talk to the hand' // Error!

// Cannot reassign the variable
// o4 = { message: "ain't gonna happen, sorry" }; // Error
```

#### Immutability 
Onveranderlijkheid heeft betrekking op alle datastructuren, onder anderen arrays, maps en sets. Dat betekent dat je geen mutatormethoden, zoals array.prototype.push kunnen aanroepen, de bestaande array zal dan wijzigen.
-	De oplossing hiervoor is door een nieuwe array, map of set terug te sturen met de gewenste wijzigingen.
```JavaScript
'use strict';

const a = Object.freeze([4, 5, 6]);

// Instead of: a.push(7, 8, 9);
const b = a.concat(7, 8, 9);

// Instead of: a.pop();
const c = a.slice(0, -1);

// Instead of: a.unshift(1, 2, 3);
const d = [1, 2, 3].concat(a);

// Instead of: a.shift();
const e = a.slice(1);

// Instead of: a.sort(myCompareFunction);
const f = R.sort(myCompareFunction, a); // R = Ramda

// Instead of: a.reverse();
const g = R.reverse(a); // R = Ramda

const map = new Map([
  [1, 'one'],
  [2, 'two'],
  [3, 'three']
]);

// Instead of: map.set(4, 'four');
const map2 = new Map([...map, [4, 'four']]);

// Instead of: map.delete(1);
const map3 = new Map([...map].filter(([key]) => key !== 1));

// Instead of: map.clear();
const map4 = new Map();

const set = new Set(['A', 'B', 'C']);

// Instead of: set.add('D');
const set2 = new Set([...set, 'D']);

// Instead of: set.delete('B');
const set3 = new Set([...set].filter(key => key !== 'B'));

// Instead of: set.clear();
const set4 = new Set();
```
### Function composition
Functies worden van rechts naar links toegepast.
-	 (f ∘ g)(x) = f(g(x)).
-	g wordt uitgevoerd, gevolgd door f
-	**libraries** zoals **Ramda** en **lodash** bieden een manier om functies samen te stellen in een soort van wiskundige manier. Hierdoor hoeft je geen geretourneerde waarde van de ene functie naar de andere functie door te geven.

### Higher-order functions
Functies kunnen net zoals variabelen worden toegewezen zoals:
-	strings of arrays
-	doorgegeven als parameters aan andere functies
-	geretourneerd worden

"
Een **callback-functie** is een functie die als argument aan een andere functie wordt doorgegeven. Deze functie kan dan worden aangeroepen tijdens de uitvoering van die functie van hogere orde (waarvan het een argument is)." (codecademy, (2021) https://www.codecademy.com/learn/game-dev-learn-javascript-higher-order-functions-and-iterators/modules/game-dev-learn-javascript-iterators/cheatsheet)









Bron: https://opensource.com/article/17/6/functional-javascript
Bron: https://medium.com/weekly-webtips/imperative-vs-declarative-programming-in-javascript-25511b90cdb7
Bron: https://www.codecademy.com/learn/game-dev-learn-javascript-higher-order-functions-and-iterators/modules/game-dev-learn-javascript-iterators/cheatsheet
```JavaScript

```
