## 📅15/05/2024 Mijn eigen branch

Om te werken in branches heeft Koen mij uitgenodigd om deel te nemen aan zijn repository. Hier kunnen we branches aanmaken. We hebben naast de main branch allemaal een persoonlijke aangemaakt waar we aan onze eigen taken werken. Om te kunnen mergen moeten we aan Koen een pull request vragen. Dit request laat een vergelijking zien van de code en kijkt of het niks zal breken. Ook moet je hierbij duidelijk uitleggen en laten zien wat je hebt gedaan. Koen kan hierna het request goedkeuren en zullen de branches mergen.

![image](https://github.com/Ryank2004/pleasurable-ui/assets/25478764/b252b7c5-8552-495d-810f-e6872d5ac80e)

## 📅17/05/2024 Formulier datum fix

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

## 📅20/05/2024 Image placeholder en hover op items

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

## 📅22/05/2024 Zoekfunctie bouwen

Ik heb een zoekfunctie gemaakt die zowel server-side als client-side werkt. Dit is hoe de search-bar eruit ziet op de website. Hij zoekt door de titels van de opgeslagen initiatieven in Directus.

<img width="600" alt="Screenshot 2024-05-31 at 10 31 33" src="https://github.com/Ryank2004/pleasurable-ui/assets/25478764/a5c98393-26aa-44d1-8ff3-051c04b094c4">

Als je iets opzoekt komt het boven het overzicht van de initiatieven te staan. Hier zoek ik op alle titels die "en" bevatten.
Het ziet er dan zo uit:

<img width="600" alt="Screenshot 2024-05-31 at 10 33 09" src="https://github.com/Ryank2004/pleasurable-ui/assets/25478764/bf410c7d-b341-45d3-8b28-9950aa3f7437">

### Hoe heb ik dit gemaakt?

Ik heb als eerst een partial gemaakt 



