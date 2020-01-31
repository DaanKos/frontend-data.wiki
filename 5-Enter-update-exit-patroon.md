# Enter update exit patroon

Een belangrijk onderdeel van frontend data en interactieve D3 toepassingen in het algemeen is het begrijpen van het enter update exit patroon.
Het geeft je de mogelijkheid om dezelfde functie (die een visualisatie creërt) meerdere keren aan te roepen, zonder dat dit problemen oplevert.
Dit patroon, bestaat uit 3 fases waarbij een duidelijk onderscheid is tussen **DOM** elementen en **DATA** elementen.

De **DOM** elementen, zijn elementen in je HTML, zoals bijv. een ```<div>```, ```<p>``` of ```<h1>```. Maar het kunnen ook elementen binnen een svg zijn, aangezien deze ook deel uit maken van de DOM. Dus ook ```<circle>```, ```<path>```, ```<rect>``` etc. zijn allemaal DOM elementen.

De **DATA** elementen, zijn elementen in de vorm van data. In d3 is dit vaak in de vorm van een JavaScript array van JavaScript objecten. Op basis van deze DATA elementen wil je een visualisatie maken.

## 1ste keer aanroepen

We geven deze **DATA** mee:
1. Appel
2. Peer
3. Citroen 

### Enter
* In de enter fase krijgen we de **DATA**, dit zijn 3 waardes.
* Omdat dit de eerste keer is dat we de functie aanroepen, zijn er nog geen **DOM** elementen.
* Omdat er nog geen **DOM** elementen zijn, maken we die aan.

```
DOM:

*<p></p>*
*<p></p>*
*<p></p>*

Tussen *sterretjes* -> dit is nieuw in de DOM
```

### Update
* Er bestaan nu 3 **DOM** elementen, maar de **DATA** is nog niet terug te zien.
* We vullen de textContent van de ```<p>``` tags met de waardes die we van de **DATA** hebben gehad


```
DOM:

<p>*Appel*</p>
<p>*Peer*</p>
<p>*Citroen*</p>

Tussen *sterretjes* -> dit is nieuw in de DOM
```

### Exit
* Het aantal elementen in de **DOM** komt overeen met het aantal elementen in de **DATA**, dus er is geen selectie van **DOM** elementen die overbodig zijn

```
DOM:

<p>Appel</p>
<p>Peer</p>
<p>Citroen</p>
```

***

**RESULTAAT DOM:**
```
<p>Appel</p>
<p>Peer</p>
<p>Citroen</p>
```

_1ste keer aanroepen - voltooid!_

***

## 2de keer aanroepen

We geven deze **DATA** mee:
1. Meloen
2. Druif 

### Enter
* In de enter fase krijgen we de **DATA**, dit zijn 2 waardes.
* Er zijn al meer **DOM** elementen dan **DATA** elementen, dus we hoeven geen nieuwe **DOM** elementen aan te maken

```
DOM:

<p>Appel</p>
<p>Peer</p>
<p>Citroen</p>
```

### Update
* Er bestaan nu 3 **DOM** elementen, maar de waardes die er in staan, komen niet overeen met de waardes van de **DATA**.
* We hebben 2 waardes in onze **DATA**, dus we passen de eerste 2 **DOM** elementen aan.
* We vullen de textContent van de ```<p>``` tags met de waardes die we van de **DATA** hebben gehad

**DOM:**
```
<p>*Meloen*</p>
<p>*Druif*</p>
<p>Citroen</p>

Tussen *sterretjes* -> dit is nieuw in de DOM
```

### Exit
* Er zijn meer **DOM** elementen dan het aantal waardes in onze **DATA**, dus er is een selectie **DOM** elementen die overbodig zijn
* De overbodige **DOM** elementen, verwijderen we

```
DOM:

<p>Meloen</p>
<p>Druif</p>
--<p>Citroen</p>--

Tussen --minnetjes-- -> dit wordt uit de dom verwijderd
```

***

**RESULTAAT DOM:**
```
<p>Meloen</p>
<p>Druif</p>
```

_2ste keer aanroepen - voltooid!_

***


## 3de keer aanroepen

We geven deze **DATA** mee:
1. Meloen
2. Druif
3. Banaan
4. Kers

### Enter
* In de enter fase krijgen we de **DATA**, dit zijn 4 waardes.
* Er zijn minder **DOM** elementen dan **DATA** waardes
* Er worden extra **DOM** elementen aangemaakt totdat het er net zoveel zijn als het aantal **DATA** waardes

```
DOM:

<p>Meloen</p>
<p>Druif</p>
*<p></p>*
*<p></p>*

Tussen *sterretjes* -> dit is nieuw in de DOM
```

### Update
* Er bestaan nu 4 **DOM** elementen, en de textContent van de eerste 2 komt ook nog eens overeen met de **DATA** waardes
* De laatste 2 zijn nog leeg, en we hebben nog niet alle **DATA** waardes verwerkt
* We vullen de textContent van de ```<p>``` tags met de waardes die we van de **DATA** hebben gehad

```
DOM:

<p>Meloen</p>
<p>Druif</p>
<p>*Banaan*</p>
<p>*Kers*</p>

Tussen *sterretjes* -> dit is nieuw in de DOM
```

### Exit
* Het aantal elementen in de **DOM** komt overeen met het aantal elementen in de **DATA**, dus er is geen selectie van **DOM** elementen die overbodig zijn

```
DOM:

<p>Meloen</p>
<p>Druif</p>
<p>Banaan</p>
<p>Kers</p>
```

***

**RESULTAAT DOM:**
```
<p>Meloen</p>
<p>Druif</p>
<p>Banaan</p>
<p>Kers</p>
```

_3de keer aanroepen - voltooid!_

***

Dit is een erg simpel voorbeeld van de werking van het patroon, maar het geeft wel een beeld van hoe het in essentie werkt.

Je kunt zien hoe ik dit patroon in mijn applicatie gebruik op [deze pagina](https://github.com/DaanKos/frontend-data/blob/master/src/utils/vizDrawDetail.js#L31).