## OpenStreetMap Einbindung


## Deutsche Bahn Fahrplan API
Die Deutsche Bahn stellt hier über eine offene Schnittstelle den Zugriff auf ihre Fahrplandaten[bank] zur Verfügung. Über eine XML/JSON basierte REST Schnittstelle werden hier dem Nutzer ermöglicht verschiedene Informationen über den Fahrplan der deutschen Bahn aufzugreifen. Diese Daten umfassen beispielsweise verschiedene Positionen von Bahnhöfen, wann ein Zug wo abfährt und ankommt und natürlich welche Strecke dieser fährt.

Diese Daten benötigen wir um in unserem Web Service erfassen zu können, wann passende Dienste der Deutschen Bahn bei der jeweiligen Anfrage ergriffen werden können. Dies ist unter anderem auch sehr wichtig, da nicht jede Mitfahrgelegenheit die gesamte Strecke von Anfang bis Ende für einen fährt und man dementsprechend auf einen anderen umsteigen muss.
