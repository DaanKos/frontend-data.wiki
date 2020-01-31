# D3 datavisualisatie

Mijn d3 datavisualisatie is op te breken in 3 delen

1. De legenda
2. De kaart
3. De detailpagina

## De legenda
* De legenda wordt tegelijkertijd met de kaart gegenereerd
* De legenda is statisch
* De legenda gebruikt altijd dezelfde data
* Er wordt een zelf samengesteld kleurschema gebruikt, gebaseerd op tableau10 van d3

## De kaart
* De kaart wordt tegelijkertijd met de legenda gegenereerd
* De kaart is statisch
* De legenda gebruikt altijd dezelfde data
* Er wordt een zelf samengesteld kleurschema gebruikt, gebaseerd op tableau10 van d3
* Wanneer de gebruiker op een land op de kaart klikt, wordt de detailpagina gegenereerd

## De detailpagina
* De detailpagina wordt gegenereerd wanneer de gebruiker op een land op de kaart klikt
* De detailpagina maakt gebruikt van een enter update exit pattern, en is dus dynamisch
* De detailpagina gebruikt de data die hij meekrijgt van het aangeklikte land op de kaart
* De detailpagina bevat een titel (de naam van het land) en een lijst van alle categorieën met object aantallen, van dit land

Ik heb mijn code geprobeerd zo duidelijk mogelijk te maken, dus voor een gedetailleerdere blik op de datavisualisatie stuur ik je graag door naar [het resultaat](https://sharp-cray-04d003.netlify.com/) (visueel) en/of [de code](https://github.com/DaanKos/frontend-data/blob/master/src/app.js) (technisch)
