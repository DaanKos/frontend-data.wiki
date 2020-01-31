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
* In de enter fase krijgen we de **DATA**, dit zijn 3 objecten.
* Omdat dit de eerste keer is dat we de functie aanroepen, zijn er nog geen **DOM** elementen.
* Omdat er nog geen **DOM** elementen zijn, maken we die aan.

**DOM:**
```
**<p>Appel</p>**
**<p>Peer</p>**
**<p>Citroen</p>**

Tussen **sterretjes** = dit is nieuw in de DOM
```

### Update
* Er bestonden nog geen **DOM** elementen, dus er valt ook niets te updaten

### Exit
* Er bestonden nog geen **DOM** elementen, dus er valt ook niets te verwijderen

_1ste keer aanroepen - voltooid!_

## 2de keer aanroepen

We geven deze **DATA** mee:
1. Meloen
2. Druif 

### Enter
* In de enter fase krijgen we de **DATA**, dit zijn 3 objecten.
* Omdat dit de eerste keer is dat we de functie aanroepen, zijn er nog geen **DOM** elementen.
* Omdat er nog geen **DOM** elementen zijn, maken we die aan.

**DOM:**
```
**<p>Appel</p>**
**<p>Peer</p>**
**<p>Citroen</p>**

Tussen **sterretjes** = dit is nieuw in de DOM
```

### Update
* Er bestonden nog geen **DOM** elementen, dus er valt ook niets te updaten

### Exit
* Er bestonden nog geen **DOM** elementen, dus er valt ook niets te verwijderen

_1ste keer aanroepen - voltooid!_