## 📅 13-05-2024 | Team bespreking

Maandag is het team bijeen gekomen om deze sprint te bespreken. Ik was hier zelf niet bij, dus zal woensdag nog even moeten vragen of ik iets gemist heb. Van de foto zie ik in ieder geval dat de sitemap zo goed als ondervanderd is, wat goed is. Ook zijn er wat andere opties bij verzonnen voor het maken van een like, zoals een duimpje of upvote/downvote.... just like reddit! :p

![330185148-1672f071-1b6a-474c-b40f-6eb27050c899](https://github.com/Ryank2004/pleasurable-ui/assets/25478764/c3e848ea-6c1c-4281-bc80-2493eb314337)


## 📅 15-05-2024 | Code afspraken

Ook hebben we wat algemene code afspraken gemaakt, zodat de code in de basis mooi en logisch blijft.

Goed gebruik van spaties en witte regels voor overzicht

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
Bij JavaScript code moet altijd een comment met uitleg

```Javascript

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
Code formatting door middel van 2 space indents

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
Class naming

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