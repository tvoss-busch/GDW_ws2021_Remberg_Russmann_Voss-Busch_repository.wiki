![](https://cdn.discordapp.com/attachments/772737194845667342/785585588132249681/Restbook.png)

**URI der Ressourcen**

Die Ressource in unserem Szenario hat die URI "https://wir-suchen-dein-fahrer.com/". Diese ist über eine SSL/TLS verschlüsselte HTTP-Verbindung erreichbar.  Zur besseren Verwendung (sowohl von Entwicklern, als auch von Privatanwendern) haben wir uns entschieden die Repräsentation dieser URI wahlweise in JSON, PDF oder XML ... anzubieten (Ergänzungen folgen).

***

**Primärressourcen**

Zu den Primärressourcen zählen bei uns die Ressourcen "/users", "/drivers", "../offers", "../bookings" und "/maps".
Unter Listenressourcen fallen in unserem Szenario etwa "/users", "/drivers", "../offers", "../bookings", da sie jeweils eine Menge von Instanzen (etwa User Accounts) repräsentieren.
Alle Path-Parameter befinden sich im URI-Bezeichner nach ".com" und sind durch einen Querstrich "/" von einander getrennt. Sie dienen dazu die Ressource vollständig zu identifizieren. Es handelt sich dabei um die folgenden Path-Parameter, die weiter unten in der Tabelle zu "Semantik der Verben" aufgelistet sind.
***

**Query-Parameter**

Die optionalen Query-Parameter, die als zusätzliche Anfrage bei einer Anfrage an den Server mitgeschickt werden, können sich ebenfalls positiv auf die Berechnungszeit der Anfragen auswirken. Sie find
en sich im Bezeichner der URI charakteristisch nach einem Fragezeichen "?", das den Path-Teil der URL abschließt. Die Query-Parameter sollten auf jeden Fall ergänzt werden, da sie nützlich sind im Zusammenhang mit Tokens und der Zugriffsauthorisierung bei bestimmten zugriffssensitiven Ressourcen (etwa Account Informationen).

***

**Semantik der Verben**

| Ressource        | GET          | POST        | PUT        | DELETE |
| -------------       |:-------------:|:-------------:|:-------------:|:-------------:|
|/users      |  Zeigt die Liste aller User |  Methode nicht erlaubt (Code 405)  |Methode nicht erlaubt (Code 405) |Methode nicht erlaubt (Code 405)|
|/users/{id}    | Zeigt die ID eines Users an  | Legt einen neuen User an, falls ID nicht vorhanden (Code 201). Ansonsten keine Änderung (Code 405).  | Legt einen neuen User an, falls ID nicht vorhanden (Code 201). | Löscht User (Code 204 bzw. 200).|
|/users/{id}/bookings      |   |   | ||
|/users/{id}/bookings/{id}      |   |   | ||
|/users/{id}/account-information     |   |   | ||  
|/drivers       |   |   | || 
|/drivers/{id} |   |   | ||
|/drivers/{id}/offers   |  Zeigt eine Liste mit Mitfahrangeboten eines spezifischen Fahrers an (Code 200) |   | ||
|/drivers/{id}/offers/{id}   | Zeigt ein spezifisches Mitfahrangebot eines spezifischen Fahrers an (Code 200)  |Legt ein neues Mitfahrangebot an, falls ID nicht vorhanden (Code 201). Ansonsten keine Änderung (Code 405).   |Legt ein neues Mitfahrangebot an, falls ID nicht vorhanden (Code 201). Ansonsten wird Mitfahrangebot geupdated (Code 200) | Mitfahrangebot aus Liste löschen (Code 204)|
|/drivers/{id}/account-information   | Zeigt User-Informationen an (Code 200)  | Legt neue User-Informationen an, falls ID nicht vorhanden (Code 201). Ansonsten keine Änderung (Code 405).  |Legt einen neue User-Informationen an, falls ID nicht vorhanden (Code 201). Ansonsten werden User-Informationen geupdated (Code 200) |User-Informationen gelöscht (Code 204)| 
|/drivers/offers   | Zeigt eine Liste mit aktuellen Mitfahrangeboten an (Code 200)  | Methode nicht erlaubt (Code 405)  |Methode nicht erlaubt (Code 405) |Methode nicht erlaubt (Code 405)|
|/drivers/offers/destinations        |  Zeigt eine Liste mit beliebten Reisezielen an (Code 200) | Methode nicht erlaubt (Code 405)  | Methode nicht erlaubt (Code 405)|Methode nicht erlaubt (Code 405)| 
|/drivers/offers/destinations/{id}        | Zeigt eine Liste mit Mitfahr-/ Reiseangeboten an (Code 200)  | Neue Route wird ausgewählt (Code 200)  |Aktuelle Route wird geupdated (Code 200) | Löscht aktuelle Suche (Code 204 bzw. 200)| 
|/maps       |  Zeigt die Map an (Code 200) |  Methode nicht erlaubt (Code 405) | Methode nicht erlaubt (Code 405)|Methode nicht erlaubt (Code 405)|
|/maps/{user-id}/tracking        | Zeigt die Route/ aktuelle Position des Users an (Code 200)  |  Methode nicht erlaubt (Code 405) | Methode nicht erlaubt (Code 405)|Methode nicht erlaubt (Code 405)| 
|        |   |   | || 
|        |   |   | || 


***
