# Bouwen

## Slider

De slider is op een hele unieke manier gemaakt. Met `transform: rotate(-90deg);` roteren we het element en daarbinnen roteren we het weer terug zodat de browser denkt dat je naar beneden scrolt maar in werkelijkheid scrol je naar de zijkant.

Zo ziet dat er uit in de CSS:
```
.outer-wrapper {
  position: fixed;
  margin-top: -2px;
  height: 100vw;
  width: 100vh;
  transform: rotate(-90deg) translateX(-100vh); /*Roteer 90 graden*/
  transform-origin: top left;
  overflow-x: scroll;
  scroll-snap-type: y mandatory;

```


***

## Persoonlijk

Het team waar ik in zit heeft al best veel voorkennis, daardoor was het voor mij lastig om soms alles begrijpen wat zij voor ogen hadden. Ik heb uiteraard veel nieuwe dingen geleerd van anderen en door zelf te coderen.

Ik heb geleerd hoe je flexbox kan toepassen, heel handig vooral met kaartjes. Door display: flex; toe te voegen kan je met flexbox werken.

<img width="399" alt="flexbox screen" src="https://user-images.githubusercontent.com/62908209/191690962-a57a18a4-4683-4572-b178-cfcf36250c94.png">


Ik vind het lastig om te kiezen wat ik nodig heb voor bijvoorbeeld de breedte en hoogte, ik gebruikte altijd pixels maar voor de accessibility wordt het afgeraden. 
Ik gebruik dan nu vaak een hulp middeltje die ik op youtube heb gevonden:


<img width="303" alt="sizecss" src="https://user-images.githubusercontent.com/62908209/191694139-203eee05-743e-4d35-ba50-c3f46b540c9d.png">
