## Mijn eigen branch

Om te werken in branches heeft Koen mij uitgenodigd om deel te nemen aan zijn repository. Hier kunnen we branches aanmaken. We hebben naast de main branch allemaal een persoonlijke aangemaakt waar we aan onze eigen taken werken. Om te kunnen mergen moeten we aan Koen een pull request vragen. Dit request laat een vergelijking zien van de code en kijkt of het niks zal breken. Ook moet je hierbij duidelijk uitleggen en laten zien wat je hebt gedaan. Koen kan hierna het request goedkeuren en zullen de branches mergen.

![image](https://github.com/Ryank2004/pleasurable-ui/assets/25478764/b252b7c5-8552-495d-810f-e6872d5ac80e)

## Code afspraken

### Goed gebruik van spaties en witte regels voor overzicht
 
```css
// Zoals het moet
.main__index--overlay h2 {
  margin: 0.2em 0;
}
 
.main__index--overlay p {
  font-size: 1em;
}
 
// Zoals het niet moet
.main__index--overlay h2{
  margin: 0.2em 0;
}
.main__index--overlay p{
  font-size: 1em;
}
```
 
### Bij JavaScript code moet altijd een comment met uitleg
 
```js
// Zoals het moet
// Laat het laad element zien als JavaScript het doet
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "block";
  });
 
  // Haal het laad element weg wanneer de DOM content geladen is
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "none";
  });
 
// Zoals het niet moet
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "block";
  });
 
  loadingElements.forEach(function (loadingElement) {
    loadingElement.style.display = "none";
  });
```
 
### Code formatting door middel van 2 space indents
 
```html
// Zoals het moet
<nav class="navigation__pc">
<ul class="navigation__pc--list">
<li><a class="menu__item" href="#">Over ons</a></li>
<li><a class="menu__item" href="/overzicht">Overzicht</a></li>
<li><a class="menu__item" href="/faq">FAQ</a></li>
<li><a class="menu__item" href="#">Contact</a></li>
</ul>
</nav>
 
// Zoals het niet moet
<nav class="navigation__pc">
<ul class="navigation__pc--list">
<li><a class="menu__item" href="#">Over ons</a></li>
<li><a class="menu__item" href="/overzicht">Overzicht</a></li>
<li><a class="menu__item" href="/faq">FAQ</a></li>
<li><a class="menu__item" href="#">Contact</a></li>
</ul>
</nav>
```
 
### Class naming
 
```css
// Zoals het moet
.block__element--modifier
 
// Bijvoorbeeld
.service__info
.service__info--active
// etc.
 
// Zoals het niet moet
.random-naam
 
// Bijvoorbeeld
.item
.item-ding
// etc.
```

## Formulier datum fix

### Probleem

Als een gebruiker het formulier wilt invullen om een nieuw initiatief aan te melden moet hij/zij een start en eind datum invullen. Hiervoor heeft Eva gewoon de standaard datumpicker gebruikt die je krijgt bij ```type: date```. Het probleem hierbij is dat de gebruiker ook een datum in het verleden kan kiezen, dat is niet de bedoeling.

### Fix

Ik wist al dat er een Javascript object was die de datum en tijd van nu bijhoud. Dat object is ```Date()```
Hiermee heb ik een JavaScript functie geschreven met een beetje hulp van het internet. 
Deze functie ziet er zo uit:

```JavaScript

// Zet een functie klaar om uit te voeren zodra de volledige pagina is geladen
window.onload = function() {
    // Creëer een nieuw Date-object dat de huidige datum en tijd bevat
    var today = new Date();
    
    // Haal de dag uit het Date-object, zet het om naar een string en vul aan met een nul als het nodig is (zodat het altijd twee cijfers heeft)
    var dd = String(today.getDate()).padStart(2, '0');
    
    // Haal de maand uit het Date-object, tel er 1 bij op (omdat JavaScript maanden van 0 telt), 
    // zet het om naar een string en vul aan met een nul als het nodig is (zodat het altijd twee cijfers heeft)
    var mm = String(today.getMonth() + 1).padStart(2, '0'); // Januari is 0!
    
    // Haal het jaar uit het Date-object
    var yyyy = today.getFullYear();
    
    // Stel het 'today' variabele opnieuw in om het te formatteren naar een standaard datumformaat dat input[type=date] kan lezen
    today = yyyy + '-' + mm + '-' + dd;
    
    // Vind het input-element met id "start_date" en stel zijn "min"-attribuut in op de huidige datum,
    // zodat geen eerdere data geselecteerd kunnen worden
    document.getElementById("start_date").setAttribute("min", today);
    
    // Doe hetzelfde voor het input-element met id "end_date"
    document.getElementById("end_date").setAttribute("min", today);
};

```

## Image placeholder en hover op items

**Wat heb ik gedaan?**

Als er geen image in Directus staat bij een initiatief, dan staat er niks. Hier hoort dan een algemene foto te staan. Zo weet de gebruiker dat hier normaal een foto staat. Ik heb dit opgelost door:

Ik heb een nieuwe image toegevoegd in de public folder bij assets. 

Dit is de oude code: 
```Html 
<img src="https://fdnd-agency.directus.app/assets/<%= service.image %>"/>
 ```

Dit is hoe ik het heb herschreven met de nieuwe image:

```html
<img loading="lazy" src="<%= service.image ? 'https://fdnd-agency.directus.app/assets/' + service.image : '/assets/360_F_248426448_NVKLywWqArG2ADUxDq6QprtIzsF82dMF.jpg' %>" alt="Image">
```

Dit heb ik vervolgens overal herhaald waar het nodig was.

**Andere kleine aanpassing**

De initiatieven op de overzicht pagina hadden geen hover. Het is wel fijn voor (oudere) gebruikers om te zien wanneer er ergens op geklikt kan worden. Hiervoor heb ik een hover animatie toegevoegd.

```css

  transition: transform 0.15s ease-in-out;
}

.overzicht__service:hover {
  transform: scale(1.05);
```
