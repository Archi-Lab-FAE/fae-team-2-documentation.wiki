### Die aktuelle Dokumentation ist [hier](https://api.fae.archi-lab.io/team-2/swagger-ui.html) abrufbar.



Ursprüngliche Konzeption. [**DEPRECATED**]

|Ressource  |Verb |URI |Semantik |Contenttype-Request | Contenttype-Response |
|-----------|-----|----|---------|--------------------|----------------------|
|Zone||||
||GET|/zone/{id}|Liefert die Zone mit der ID ||application/json|
||POST|/zone|Erstellt eine Zone|application/json|application/json|
||PUT|/zone|Akutalisiert eine Zone|applicaiton/json|applicaiton/json|
|Positionssender||||
||GET|/positionssender/{id}|Liefert den Positionssender mit der ID ||application/json|
||GET|/positionssender|Liefern alle Positionssender um die Position mit Radius|application/json|application/json|
||GET|/positionssender/{id}/zone|Ermittelt, ob der Sender sich momentan in einer Zone aufhält ||application/json|
||GET|/positionssender?zoneId={id}/|Liefert alle Positionssender in einer Zone||application/json|
||POST|/positionssender|Erstellt einen Positionssender |application/json|application/json|
||PUT|/positionssender|Aktualisiert einen Positionssender |application/json|application/json|
|DemenziellErkrankter||||
||GET|/demenziellerkrankter|Liefert einen demenziell Erkrankten zurück ||application/json|
||POST|/demenziellerkrankter|Erstellt einen demenziell Erkrankten |application/json|application/json|
||PUT|/demenziellerkrankter|Aktualisiert einen demenziell Erankten |application/json|application/json|
