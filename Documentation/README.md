# Métro de Lyon

This simulation is a representation of the Lyon Metro network in 2027. The system consists of four railways labelled Lines A-D which connect the suburbs of to the city centre. An unusual feature of the Lyon metro is that unlike other subway systems within France trains run on the left hand side.

Simulation developed by Krizar, special thanks to Mohan for improving the timetable.

## Overview of Lines

### Line A

Line A was originally built in 1978 operating between Lyon Perrache at the south of the city, a terminus for many regional rail services, to Bonnevay-Astroballe in the west with a further extension to the rail interchange at Vaulx-en-Velin opening in 2007. The line uses Alstom built MPL 75 rubber-tyred electric multiple units.

### Line B

Line B operates services between from the south-western side of Lyon to the city centre, since opening in 1978 it was extended from Stade der Garland in the west to Gare d'Ouillins and then Hôpital Lyon Sud. The line uses automatic Alstom MPL 16 rubber-tyred electric multiple units.

### Line C

Line C is the most unusual of the network in that it operates in parts using a rack and pinion system climbing from Hôtel de Ville Louis Pradel to Croix-Paquet in the north of the city, a later extension then being added as an adhesion railway to Cuire. Due to the step gradients speeds are restricted to around 21km/h. The line uses Alstom/SLM MCL 80 electric multiple units.

### Line D

Line D runs from the north-west to the south-east of Lyon. It opened in 1991 between George du Loup and Grange Blanche, with extensions in both directions to Gare de Vénissieux and Gare de Vaise opening in 1992 and 1997 respectively. The line is operated by MPL 85 automatic electric multiple units built by Alstom. 


## Locations

All 42 stations are included within the map:

| Line A | Line B | Line C | Line D |
|---|---|---|---|
| Perrache | Charpennes–Charles Hernu | Hôtel de Ville–Louis Pradel | Gare de Vaise–Gérard Collomb |
| Ampère–Victor Hugo | Brotteaux | Croix-Paquet | Valmy |
| Bellecour | Gare Part-Dieu–Vivier Merle | Croix-Rousse | Gorge de Loup |
| Cordeliers | Place Guichard–Bourse du Travail | Hénon | Vieux Lyon–Cathédrale Saint-Jean |
| Hôtel de Ville–Louis Pradel | Saxe–Gambetta | Cuire | Bellecour |
| Foch | Jean Macé | | Guillotière–Gabriel Péri |
| Masséna | Place Jean Jaurès | | Saxe–Gambetta ⤷ B |
| Charpennes–Charles Hernu | Debourg | | Garibaldi |
| République–Villeurbanne | Stade de Gerland Le LOU | | Sans Souci |
| Gratte-Ciel | Gare d'Oullins | | Monplaisir–Lumière |
| Flachet–Alain Gilles | Oullins Centre | | Grange Blanche |
| Cusset | Saint-Genis-Laval Hôpital Lyon Sud | | Laënnec |
| Laurent Bonnevay–Astroballe | | | Mermoz–Pinel |
| Vaulx-en-Velin–La Soie | | | Parilly |
| | | | Gare de Vénissieux |

In addition the 3 main depots serving the network:

- La Podrette (Lines A and D)
- Hénon (Line C)
- Thioley (Line D)


## Simulation

As there is no official schedule for services the time intervals have been approximated. In this first release the included timetable is designed to be moderate in difficulty with service frequency every ~10 minutes with the recommendation being to run 2-4x speed.

### Tips

- Be careful when routing trains from the depot at the start of the simulation, make sure to route a service into a location from which it can resume its schedule.
- Be ahead of demand by setting routes at termini in advance of arrival times.

## Development

Contributions are welcome for this project, however I ask that they be reviewed and tested in full by a _human_ user. Such contributions can be made via GitHub where the project is hosted, the repository can be found [here](https://github.com/Railway-Op-Sim/FR-Lyon-Metro). I ask that any copy of this project acknowledge the contributions of the original author.
