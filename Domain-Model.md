<!--#### Anmerkungen SB 29.11. (bitte nach Bearbeitung löschen)
* ~~Zuordnung Events zu Domain Model fehlt komplett!~~
* ~~Events nicht dokumentiert~~
* ~~Ergebnis Event Storming nicht dokumentiert~~
* ~~Domain Model muss erläutert werden~~
* ~~Faustregel: Jede Entity muss im Glossar auftauchen => Heimbewohner?~~-->


![](https://raw.githubusercontent.com/Archi-Lab-FAE/fae-team-2-documentation/master/pictures/Domain-Model.png)

# Beschreibung zum Domain Model

Der [demenziell Erkrankte](https://fae.archi-lab.io/glossary/2019/11/15/Glossary-dementiell-Erkrankter.html) wird definiert durch eine BewohnerID und einen Namen. Diese Person besitzt einen oder mehrere [Positionssender](https://fae.archi-lab.io/glossary/2019/11/15/Glossary-Positionssender.html). Der Sender wird definiert durch eine ID und ein letztes Signal. Der Sender ist dann wichtig, wenn die erkrankte Person die mit dem Sender präparierten Schuhe anzieht und damit rausgeht. Der Sender ermittelt eine Position, die Längengrad und Breitengrad enthält. Dies geschieht immer dann, wenn sich der Standort der erkrankten Person ändert, d.h. wenn z.B. ein Spaziergang gemacht wird und/oder der Friedhof besucht wird.

Mithilfe der Positionen gewohnter Orte/ungewohnter Orte werden [gewohnte Zonen](https://fae.archi-lab.io/glossary/2019/12/02/Glossary-gewohnte-Zone.html) bzw. [ungewohnte Zonen](https://fae.archi-lab.io/glossary/2019/12/02/Glossary-ungewohnte-Zone.html) definiert. Diese Zonen besitzen außerdem eine Toleranz, um die Grenzen abzuschwächen und um Fehlalarme zu reduzieren. Eine erkrankte Person hält sich außerhalb des Toleranzbereiches gleichzeitig in einer der Zonen auf. Innerhalb des Toleranzbereichs kann es vorkommen, dass sich die Person sowohl in einer ungewohnten als auch in einer gewohnten Zone befindet. Beim Verlassen einer Zone wird i.d.R. eine andere Zone betreten.