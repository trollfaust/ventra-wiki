---
tags:
  - "#Location"
aliases:
type: Settlement
subType:
  - Großstadt
dominion:
location:
  - "[[Khelland]]"
art: 99 - Meta/Resources/Utility/Placeholder_Land.webp
languages:
  - "[[Khelisch]]"
  - "[[Xyraxisch]]"
  - "[[Helisch]]"
publish: true
---
# `=this.file.name`

> [!recite]+ Kurzbeschreibung
> An der östlichen Küste Khellands liegt dessen Hauptstadt Kryst.

## Infos
| Typ | Sub-Type | Übergeordnet | Bevölkerungszahl | Herrschaft | Regierungsform | Import | Export | Sprachen | Art | Öffentlich |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `INPUT[LocationType][inlineSelect:type]` | `INPUT[LandType][inlineListSuggester:subType]`(Land)<br>`INPUT[SettlementType][inlineListSuggester:subType]`(Ortschaft)<br>`INPUT[POIType][inlineListSuggester:subType]`(POI) | `INPUT[inlineListSuggester(optionQuery(#Location AND !"99 - Meta"), useLinks(partial)):location]` | `INPUT[number:population]` | `INPUT[inlineListSuggester(optionQuery(#Organisation OR #Character AND !"99 - Meta"), useLinks(partial)):dominion]` | `INPUT[GovernmentType][inlineListSuggester:governmenttype]` | `INPUT[Goods][inlineListSuggester:import]` | `INPUT[Goods][inlineListSuggester:export]` | `INPUT[inlineListSuggester(optionQuery(#Language AND !"99 - Meta"), useLinks(partial)):languages]` | `INPUT[imageSuggester(class(input-image),optionQuery("")):art]` | `INPUT[toggle:publish]` |
An der östlichen Küste [[Khelland|Khellands]] zur [[Kernsee]] um am Fluss [[Krylass]] liegt Kryst, die Hauptstadt der Nation. Seit der Expansion des Xyraxischen Schienennetzes nach [[Khelland]] und ins [[Königreich Heldam]] in den Jahren 163 bis 185 der [[Ära der Hoffnung]] ist Kryst auch an dieses angeschlossen.

## Sonstiges


> [!note|bg-c-blue]- Tabellen
> ``` dataview
> TABLE WITHOUT ID link(file.name) AS Unterlocation, type AS Typ, subType AS Sub-Typ, join(link(dominion),", ") AS Herrscher
> FROM !"99 - Meta"
> WHERE contains(location, this.file.link) AND contains(tags, "#Location")
> SORT file.name ASC
> ```
> ``` dataview
> TABLE WITHOUT ID link(file.name) AS Organisation, type AS Typ, join(link(ruler),", ") AS Oberhaupt
> FROM !"99 - Meta"
> WHERE contains(location, this.file.link) AND contains(tags, "#Organisation")
> SORT file.name ASC
> ```
> ``` dataview
> TABLE WITHOUT ID link(file.name) AS Person, join(link(occupation),", ") AS Beruf, join(link(organizations),", ") AS Organisationen
> FROM !"99 - Meta"
> WHERE contains(location, this.file.link) AND contains(tags, "#Character") AND !contains(condition, "Tot")
> SORT file.name ASC
> ```
> ``` dataview
> TABLE WITHOUT ID link(file.name) AS Quest, status AS Status
> FROM !"99 - Meta"
> WHERE (contains(locations, this.file.link) OR contains(location, this.file.link)) AND contains(tags, "#Story")
> SORT file.name ASC
> ```
