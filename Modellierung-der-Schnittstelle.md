![](https://cdn.discordapp.com/attachments/772737194845667342/785585588132249681/Restbook.png)

**URI der Ressourcen**

Die Ressource in unserem Szenario hat die URI "https://wir-suchen-dein-fahrer.com/". Diese ist über eine SSL/TLS verschlüsselte HTTP-Verbindung erreichbar.  Zur besseren Verwendung (sowohl von Entwicklern, als auch von Privatanwendern) haben wir uns entschieden die Repräsentation dieser URI wahlweise in JSON, PDF oder XML ... anzubieten (Ergänzungen folgen).

***

**Primärressourcen**

Zu den Primärressourcen zählen bei uns die Ressourcen "Users", "Drivers", "Maps", "Offers", "Bookings" und "Maps".
Unter Listenressourcen fallen in unserem Szenario etwa "User mit ÖPNV-Ticket".
Alle Path-Parameter befinden sich im URI-Bezeichner nach ".com" und sind durch einen Querstrich "/" von einander getrennt. Sie dienen dazu die Ressource vollständig zu identifizieren. Es handelt sich dabei um die folgenden Path-Parameter, die weiter unten in der Tabelle zu "Semantik der Verben" aufgelistet sind.
***

**Query-Parameter**

Die optionalen Query-Parameter, die als zusätzliche Anfrage bei einer Anfrage an den Server mitgeschickt werden, können sich ebenfalls positiv auf die Berechnungszeit der Anfragen auswirken. Sie find
en sich im Bezeichner der URI charakteristisch nach einem Fragezeichen "?", das den Path-Teil der URL abschließt. Die Query-Parameter sollten auf jeden Fall ergänzt werden, da sie nützlich sind im Zusammenhang mit Tokens und der Zugriffsauthorisierung bestimmter Ressourcen.

***

**Semantik der Verben**

| Ressource        | GET          | POST        | PUT        | DELETE |
| -------------       |:-------------:|:-------------:|:-------------:|:-------------:|
|/users      |  Zeigt die Liste aller User |    | ||
|/users/{id}    | Zeigt die ID eines Users an  | Legt einen neuen User an, falls ID nicht vorhanden (Code 201). Ansonsten keine Änderung (Code ).  | Legt einen neuen User an, falls ID nicht vorhanden (Code 201). | Löscht User (Code 200).|
|/users/{id}/bookings      |   |   | ||
|/users/{id}/bookings/{id}      |   |   | ||
|/users/{id}/account-information     |   |   | ||  
|/drivers       |   |   | || 
|/drivers/{id} |   |   | ||
|/drivers/{id}/offers   |   |   | ||
|/drivers/{id}/offers/{id}   |   |   | ||
|/drivers/{id}/account-information   |   |   | || 
|/drivers/offers   |   |   | ||
|/maps       |   |   | ||
|/maps/{user-id}/tracking        |   |   | || 
|        |   |   | || 
|        |   |   | || 


***
