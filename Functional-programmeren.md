# Wat is functioneel programmeren?
Functioneel programmeren is een paradigma waarbij onveranderlijkheid (Immutability) en staatloosheid begrippen worden gebruikt. Het paradigma volgt het declaratieve patroon dat zich richt op wat je van de computer wilt, zonder te specificeren hoe het programma het resultaat moet bereiken. Het belangrijkste onderdeel in FP is het schrijven van functies. Je gaat dan functies schrijven die gegevens opnemen als “invoer”, vervolgens worden deze gegevens berekend en geretourneerd door een functie als “uitvoer”.  Het is uitsteken geschikt voor gegevensverwerking, gelijktijdigheid, kritisch en serverloze systemen. 

### Waarom is FP belangrijk? 
* Code structuur is leesbaar
* Code is herbruikbaar
* Code is draagbaar
* Code is snel en eenvoudig te coderen
* Het is kort, testbaar, maakt gelijktijdigheid mogelijk en krachtig.


## Pure functies
In FP wordt er onderscheid gemaakt tussen pure en onzuivere functies.Bij Pure functies moeten de volgende eigenschappen aan voldoen:
-	Referentiele transparantie: hierbij geeft de functie altijd dezelfde retourwaarde voor dezelfde argumenten terug. Dit houdt in dat de functie niet afhankelijk kan zijn van een veranderlijke toestand.
-	Bijwerkingen vrij (side-effect): In deze functie kan je geen bijwerkingen veroorzaken. Dit zorgt ervoor dat je minder fouten kan maken, doordat je het niet zomaar kan wijzigen of het opnieuw toewijzen aan een variabelen.

#### Voordelen van pure functies
-	Makkelijk om te debuggen, omdat ze niet afhankelijk zijn van een opnieuw toegewezen variabelen.
-	De retourwaarde kan in de cache of in het “geheugen” worden opgeslagen. Hierdoor kan je de code hergebruiken.
-	Ze zijn gemakkelijker te testen omdat er geen afhankelijkheden zijn (zoals logging, Ajax, database, enz.) 

### Voorbeeld pure functie
Hieronder wordt een voorbeeld weergegeven van een pure functie. Waarbij je twee getallen doorgeeft, die vervolgens geretourneerd worden als twee opgetelde getallen. Het doet niets buiten de functie en het heeft geen waarden die de geretourneerde waarde binnen de functie veranderen.

```JavaScript
const add = (a, b) => a + b;

}
```

## Voorbeeld onzuivere functies
### Voorbeeld onzuivere functie 1:
De variabele ‘x’ staat buiten de functie van ‘setX’, waardoor het niet meer puur is en side-effect veroorzaakt.
```JavaScript
let x;
const setX = val => x = val;
}
```

### Voorbeeld onzuivere functie 2:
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

## Immutability 
Onveranderlijkheid (Immutability) betekent dat gegevens niet kan worden gewijzigd nadat het is gedefinieerd. In JS zijn primitieve waarden onveranderlijkheid (Immutability), dit omvat getallen, booleans, strings etc. 

Om objecten onveranderlijk (Immutability) te maken, moeten we ze bevriezen.
- De methode Object.freeze() bevriest een object. Daarmee kan je in deze methode niets meer worden aan toegevoegd of verwijderen uit de propertysets  

## Voorbeeld bevriezing level
De bovenstaande functie hieronder doorloopt elk niveau van een object en roept Object.freeze erop aan. Dit betekent dat het hele geneste object onveranderlijk is.
```JavaScript
const deepFreeze = (obj) => {
  for (let prop of Object.keys(obj)) {
    if (typeof obj[prop] === 'object') {
      Object.freeze(obj[prop]);
      deepFreeze(obj[prop]);
    }
  }
}

// bron: https://levelup.gitconnected.com/functional-programming-concepts-in-javascript-87a2d28bd2dd
```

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

// bron: https://opensource.com/article/17/6/functional-javascript
```

## Function composition
Functies worden van rechts naar links toegepast.
-	 (f ∘ g)(x) = f(g(x)).
-	g wordt uitgevoerd, gevolgd door f
-	**libraries** zoals **Ramda** en **lodash** bieden een manier om functies samen te stellen in een soort van wiskundige manier. Hierdoor hoeft je geen geretourneerde waarde van de ene functie naar de andere functie door te geven.

## First-class functions
Een functie van de eerste klasse kan een argument zijn voor een andere functie, het kan worden toegewezen aan een variabele, in het algemeen kan het net als elk ander object worden behandeld.

### Voorbeelden first-class
functie toegewezen aan variabelen
```JavaScript
const sayHi = () => {
    return 'Hi ';
}
console.log(sayHi()); // Outputs: Hi
```

Functies in JS kunnen als argumenten aan een functie worden doorgegeven:
```JavaScript
const sayHiToSomeone = (callback, name) => {
    return callback() + ' ' + name;
}
console.log(sayHiToSomeone(sayHi, 'Max')); // Outputs: Hi Max
```

Functies in JS kunnen worden geretourneerd vanuit een functie:
```JavaScript
const greeterConstructor = greeting => {
    return country => {
        return greeting + ' ' + country;
    }
}
const engGreeter = greeterConstructor('Welcome to ');
console.log(engGreeter('England.')); // Outputs: Welcome to England.
const gerGreeter = greeterConstructor('Welkom Bij ');
console.log(gerGreeter('Duits.')) // Outputs: Welkom Bij Duits.
```

bron: https://maddevs.io/blog/functional-programming-principles-in-javascript/  

## Higher-order functions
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
