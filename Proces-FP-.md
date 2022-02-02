# Proces: Functional programming 

## Week 1 – 25 oktober t/m 29 oktober 2021 
**Maandag** <br/>
De les begon vrij vroeg in de ochtend met een introductie over de tech-track onderdelen. We kregen een uitleg hoe de vakken zijn opgebouwd, wat de planningen zijn en wat er verwacht wordt van de studenten. Hierna kregen we een vragenlijst om in te vullen, dat vervolgens een dataset vormde. Verder kregen we ook de opdracht om na te denken wat je met deze dataset kan doen.

Voor dit vak heb ik een nieuwe repo aangemaakt en dit gekoppeld aan VSCode. Na het invullen van de enquête heb ik de vragen geanalyseerd en informatie opgezocht wat FP inhoudt. 

**Dinsdag** <br/>
Vandaag hebben wij een recap les gekregen over block tech en een refresh les over JavaScript. Ook hebben wij vandaag de dataset van de vragenlijst tot ons beschikking gekregen in een JSON-bestand. Vervolgens kregen we uitleg hoe je een dataset op een gemakkelijke manier kan opschonen.

Als eerst heb ik gekeken naar de dataset en heb ik genoteerd wat mij opviel, zoals antwoorden werden gegeven met hoofdletters of zonder, antwoorden dat ontbrak, meerdere antwoorden gegeven zijn enz. Vervolgens had ik het JSON-bestand toegevoegd aan mijn project in VSCode en dit geprobeerd te laten runnen in mijn terminal.

```JavaScript
const dataset = require('./tech-track-dataset.json')
console.log(dataset)
```

**Woensdag** <br/>
-	Presentatie over github en wiki gevolgd 

Vandaag heb ik de theorie FP doorgenomen en gekeken hoe ik pure functie kan toepassen. Ook heb ik een server (express) opgezet, maar dit hoefde uiteindelijk niet omdat we alleen in de terminal werken.

**Donderdag**<br/>
Vandaag ben ik aan de slag gegaan met het opschonen van data. Als eerst ben ik begonnen met het uitzoeken hoe ik bepaalde data kan weergeven en het weergeven in kleine letters.

Gegevens omzetten in kleine letters
```JavaScript
function cleaningLetters(string) {
	if (typeof string === "string") {
		return string.toLowerCase()
	}
	else {
		return string
	}
}
```

Gegevens weergeven, antwoorden "Wat wil je worden als je groot bent?"
```JavaScript
function getValue(vraag) {
        // manipuleren van data
	const OBJECT = Object.assign({}, data) 
	return Object.entries(OBJECT).forEach(([key, value]) => {
		console.log(`${key}, ${value[vraag]}`)

		//data in kleine letters
		console.log(`${key}, ${cleaningLetters(value[vraag])}`)
	})
}
getValue('Wat wil je worden als je groot bent?')
```

Bron: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/entries 

## Week 2 – 1 november t/m 5 November 2021
**Maandag**<br/>
- Api uitgekozen

