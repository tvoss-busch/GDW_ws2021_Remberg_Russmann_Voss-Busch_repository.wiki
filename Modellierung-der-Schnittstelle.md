![](https://cdn.discordapp.com/attachments/772737194845667342/785585588132249681/Restbook.png)

Definition der verschiedenen Ressourcen und Parameter

Die Ressource in unserem Szenario hat die URI "https://wir-suchen-dein-fahrer.com/". Diese ist über eine SSL/TLS verschlüsselte HTTP-Verbindung erreichbar.  Zur besseren Verwendung (sowohl von Entwicklern, als auch von Privatanwendern) haben wir uns entschieden die Repräsentation dieser URI wahlweise in JSON, PDF oder XML ... anzubieten (Ergänzungen folgen).
Zu den Primärressourcen zählen bei uns die Ressourcen "Users", "Drivers", "Maps", "Offers", "Bookings", "Tracking".
Unter Listenressourcen fallen in unserem Szenario etwa die "Kunden aus Deutschland", "Kunden aus der EU", "Außereuropäische Kunden". Hier werden Mengen zusammengefasst, weil sie sich durch disjunkte Charakteristika auszeichnen und dadurch besser getrennt bearbeitet werden sollten. Dies könnte sich vorallem bei größeren Datenmengen positiv auf die Berechnungszeit auswirken.
Alle Path-Parameter befinden sich im URI-Bezeichner nach ".com" und sind durch einen Querstrich "/" von einander getrennt. Sie dienen dazu die Ressource vollständig zu identifizieren. Es handelt sich dabei um die folgenden Path-Parameter: Users, Drivers, Maps, Offers, Bookings, Tracking.

Die optionalen Query-Parameter, die als zusätzliche Anfrage bei einer Anfrage an den Server mitgeschickt werden, können sich ebenfalls positiv auf die Berechnungszeit der Anfragen auswirken. Sie finden sich im Bezeichner der URI charakteristisch nach einem Fragezeichen "?", das den Path-Teil der URL abschließt. Die Query-Parameter sollten auf jeden Fall ergänzt werden.


