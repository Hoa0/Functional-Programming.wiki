**Referential transparency:**
De retourwaarde in een functie wordt altijd dezelfde argumenten meegeven. De functie is niet afhankelijk van een veranderlijke toestand.



**Side-effect free:**
Bij het gebruiken van een functie kunnen er minder fouten veroorzaakt worden doordat je niet zomaar kan wijzingen van een veranderlijk object of het opnieuw toewijzen van een variabelen.


In dit voorbeeld is de input hetzelfde als de returnwaarde
```JavaScript
function multiply(a, b) {
return a * b;
}
```

In dit voorbeeld
```JavaScript
let heightRequirement = 46;

// Impure because it relies on a mutable (reassignable) variable.
function canRide(height) {
  return height >= heightRequirement;
}

// Impure because it causes a side-effect by logging to the console.
function multiply(a, b) {
  console.log('Arguments: ', a, b);
  return a * b;
}
```

bron: https://opensource.com/article/17/6/functional-javascript
```JavaScript

```
