## Week 1

Ik heb gekozen voor de vuurwerkshow als eindopdracht. Hierbij ligt bij mij eigenlijk de uitdaging al bij het animeren. Ik heb hier nog maar weinig ervaring mee en zal daar dan ook nog veel over moeten leren.
Mijn idee is om het vuurwerk vanaf een brug af te laten gaan. Waarbij de gebruiker de vuurwerkshow begint als hij/zij het vuurwerk aansteekt met een aansteker.

## Week 2
 
Ik heb besloten om huisjes te gaan maken in plaats van een brug. Deze huisjes heb ik gemaakt met ```clip-path```. Door gebruik te maken van clip-path kan ik de vorm van het dak creëren. Ik vond het eerst wel lastig om te begrijpen hoe een clip-path werkt en heb veel gekeken naar hoe dit in een clip-path generator wordt gedaan en daarna ben ik er zelf mee gaan oefenen en heb ik mijn huisje kunnen creëren.

De code voor de vorm van het huisje:

```css
main > div:nth-of-type(2) {
  position: absolute;
  bottom: 0;
  left: 10vmin;
  height: 45vmin;
  width: 35vmin;
  background: rgb(65, 30, 110);
  clip-path: polygon(0 50%, 50% 0, 100% 50%, 100% 100%, 0 100%, 0 50%);
  /* using clippath to create triangle shape for the roof of the house */
}
```

Verder ben ik ook mijn eerste vuurwerk gaan maken. 

```css
main > div:nth-of-type(3) {
  position: absolute;
  left: 60vmin;
  top: 25vmin;
  transform: scale(0.7);
}

div > div {
  position: absolute;
  width: 0.3vmin;
  height: 10vmin;
  transform-origin: center;
  /* transform origin sets the origin for the transformation, so the point from witch the transformation starts */
  overflow: hidden;
}

main > div:nth-of-type(3) > div:nth-child(1) {
  transform: rotate(0deg) translateY(-0.9em);
}
/* every child has another translateY */

input[type='radio']:first-of-type:checked ~ div:nth-of-type(3) > div::before {
  content: '';
  position: absolute;
  left: 0;
  right: 0;
  top: 100%;
  height: 5vmin;
  background-color: #f5cf52;
  animation: explosion 2.5s ease-in-out infinite;
  animation-delay: 2.5s;
}

@keyframes explosion {
  0% {
    top: 100%;
  }
  33%,
  100% {
    top: -50%;
  }
}
```

Het vuurwerk bestaat uit een div, met daarin weer divs. Elke div in de main div is een streep van het vuurwerk. Ik maak voor mijn vuurwerk tevens gebruik van ::before, een nieuwe CSS-techniek voor mij. Op de before's zet ik dan de animatie waarmee ik het vuurwerk laat exploderen.
Voor de animatie maak ik gebruik van een keyframe, waarmee ik de top van de divs verander en waardoor het effect van de explosie ontstaat. Verder zet ik op het vuurwerk die ook een vuurpijl heeft (een andere div met zijn eigen animatie e.d.) een animation-delay, zodat het vuurwerk pas explodeert wanneer de vuurpijl op de hoogte is van waar het vuurwerk afgaat. Zo creëer ik het vuurwerk waarbij er een vuurpijl vanaf de grond omhoog schiet en in de lucht explodeert.

Op dit moment heb ik dit als output.

![Output week 2](https://github.com/lottekoblens/firework/blob/main/images/output-week2.gif)

De code die daarbij hoort is [hier](https://github.com/lottekoblens/firework/tree/7e25ad32dd8fed5ba19809d0b007007ab873ff3a) te vinden.
Ik heb deze week een huisje gemaakt met CSS en die heb ik gecloned met ```-moz-element```. Zodat ik niet nog een keer het huisje moet creëren met CSS, maar zodat ik het ene huisje wat ik heb gemaakt als het ware kan hergebruiken.
Om het tweede huisje te maken voeg je daar onderstaande code aan toe. Je zegt dat de achtergrond van het tweede huisje gemaakt moet worden met hetgeen van het element met het id 'house'. Deze moet zich niet repeaten, omdat je wilt dat hij op dezelfde manier gemaakt wordt als het eerste huisje. En je geeft hem een background-size van 100% 100% mee.

```css
background: -moz-element(#house) no-repeat;
background-size: 100% 100%;
```

## Week 3

Ik heb geprobeerd een lont te maken met behulp van een ```clip-path```. Hij staat bij onderstaande afbeelding linksboven in de hoek. Het lukte mij niet om dit mooi te krijgen en om het responsive te maken, dus heb ik besloten me meer te focussen op het aanpassen van mijn vuurwerkshow op basis van dark en light mode. De code waarmee ik de lont heb geprobeerd te maken is [hier](https://github.com/lottekoblens/firework/tree/ea8bfd307162d1b89cb57bdf4170a9a0d01844b6) te vinden.

![Lont](https://github.com/lottekoblens/firework/blob/main/images/lont-try.png)

Om ervoor te zorgen dat de kleuren veranderen in light mode heb ik gebruik gemaakt van ```@media (prefers-color-scheme: light){}```. In light mode pas ik de kleuren van veel dingen aan: 
* de huisjes
* het vuurwerk 
* de labels waarmee de vuurwerkshows gestart worden
* de achtergrond

Hierna ben ik gaan proberen om mijn vuurwerk opnieuw te maken maar dan met minder divs. Dus juist door meer gebruik te maken van ::before en ::after. Dit heb ik geprobeerd en ik heb er ook samen met Vasilis naar gekeken, maar ik kreeg het niet voor elkaar. De code ervan is [hier](https://github.com/lottekoblens/firework/tree/2cec869a8c828164d68dfbebe9c2c1c3f6f7f260) te vinden.

Omdat het niet lukte om mijn vuurwerk te maken met minder divs, ben ik gaan proberen om mijn vuurwerk te clonen. Wederom is dit ook niet gelukt, dit komt ook omdat ik maar weinig over -moz-element kan vinden. Het lijkt erop dat het -moz-element niet goed werkt wanneer ergens een transform op zit. Op mijn vuurwerk zit dit wel en daarom denk ik dat het niet kan gaan werken, maar dit weet ik dus niet zeker omdat ik er niet voldoende van kan vinden op internet.

De code waarin in het probeer, vind je [hier](https://github.com/lottekoblens/firework/commit/e526571ddce3a1e6f8906964894c454986a83b02).

Ik ben nog verder gaan experimenteren met ander vuurwerk en heb hierbij radio buttons gebruikt om het verschillende vuurwerk te kunnen starten. 

![Output week 3](https://github.com/lottekoblens/firework/blob/main/images/output-week3.gif)

## Week 4

Naar aanleiding van het feedback gesprek in week 3 heb ik besloten dat ik de radio buttons nog wat aantrekkelijker wil maken, door er bijvoorbeeld een bepaalde vorm van te maken. Dit wil ik gaan doen met box-shadows. Hier heb ik nog geen ervaring mee, maar het lijkt me leuk om daar iets mee te gaan maken.

Voor het eerste label heb ik uiteindelijk box-shadows gebruikt om de vorm van het vuurwerk te creëren. Dit was uiteindelijk minder moeilijk dan ik van tevoren dacht. Onderstaande code creëert de vorm van het label.

``` css
box-shadow: -0.6em -0.5em red, -1em -1em red, -1.5em -1.5em red, -2em -2em red, -2.3em -2.3em red, 0em -0.5em yellow, 0.1em -1.1em yellow,
    0.2em -1.7em yellow, 0.3em -2.3em yellow, 0.4em -2.9em yellow, 0.5em 0em red, 1.1em -0.2em red, 1.7em -0.5em red, 2.4em -0.8em red,
    3em -1.05em red, 0.5em 0.4em yellow, 0.8em 0.8em yellow, 1.3em 1.3em yellow, 1.8em 1.8em yellow, 2.2em 2.2em yellow, 0.1em 0.8em red,
    -0.2em 1.2em red, -0.3em 1.6em red, -0.5em 2.2em red, -0.7em 2.8em red, -0.5em 0.4em yellow, -1.1em 0.4em yellow, -1.5em 0.6em yellow,
    -2em 0.8em yellow, -2.5em 1em yellow; 
```

Omdat het maken van de vorm met box-shadows makkelijker was dan ik dacht, ben ik verder gaan kijken wat ik nog kon gaan toevoegen aan mijn vuurwerkshow. Ik kreeg het idee om te gaan kijken of er een font bestond die een soort van vormen heeft voor letters die lijken op vuurwerk. 

Deze heb ik uiteindelijk gevonden en ben ik gaan gebruiken om nog een derde soort vuurwerk te creëren. Ik heb het font ingeladen door @font-face te gebruiken en hiermee het font toe te voegen.

```css
@font-face {
  font-family: 'Fireworks';
  src: url('../Shapes.otf') format('opentype');
}
```

## Oplevering

De uiteindelijke vuurwerkshow is te bekijken via [hier](https://lottekoblens.github.io/firework/)

Ik ben tevreden met het eindresultaat en ik heb veel nieuwe CSS-technieken geleerd tijdens het maken van de vuurwerkshow. 

* Clip-path
* -moz-element
* Box-shadow
* @font-face
* Animations
* ::before & ::after
* Cursor (aanpassen naar afbeelding)
* CSS selectoren
* Filter: blur()
* Filter: hue()
* @media (prefers-color-scheme)
* Vmin (was nieuw voor mij, heb ik mijn show volledig responsive mee kunnen maken)
