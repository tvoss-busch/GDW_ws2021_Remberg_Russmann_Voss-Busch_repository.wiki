(1)![Domänenmodell Online-Mitfahrdienste](https://media.discordapp.net/attachments/772737194845667342/786355359618170880/DBMS-ER-Diagramm_UML-Notation.png?width=1397&height=676)
(Link: https://media.discordapp.net/attachments/772737194845667342/786355359618170880/DBMS-ER-Diagramm_UML-Notation.png?width=1397&height=676)

(1) Das obere Domänenmodell behandelt die Domäne der Online-Mitfahrdienste. Um die Beziehungen der einzelnen Entitäten klarer zu verdeutlichen, wird hier die aus der ERM-Modellierung bekannte Krähenfuß-Notation benutzt. Zudem sind die Beziehungen durch jeweils ein Attribut bezeichnet. 



(2)![Modell_1](https://media.discordapp.net/attachments/772737194845667342/786580786777817088/Untitled_Diagram_1.png?width=1047&height=676)
(Link: https://media.discordapp.net/attachments/772737194845667342/786580786777817088/Untitled_Diagram_1.png?width=1047&height=676)

(2) Dieses Modell ist kein reines Domänenmodell. Es legt eher den Fokus auf die Verortung unseres Services im System der Web Services, die in unserem Projekt eingebunden sind. Wir haben uns (vorerst) gegen dieses Modell entschieden, weil uns die Dokumentation zur BlaBlaCar API fehlt. Diese haben wir bei BlaBlaCar angefragt, aber haben bis dato keine Antwort erhalten. Wir können daher nicht abschätzen, welche Optionen uns die API bieten könnte und ob die Realisierung unserer Projekts damit sicher gestellt wäre.
Als weiteren Grund, nicht die API von BlaBlaCar zu verwenden, ist die undurchsichtige Verwaltung der User Accounts. Ein User müsste demnach, so die Hypothese, einen Account mit BlaBlaCar und mit unserem Service verknüpfen. Dies würde zu einer Redundanz der Daten führen.

In diesem Modell sind die einzelnen Service Provider noch nicht spezifiziert, sondern besitzen nur einen allgemeinen Bezeichner, der die Domäne benennt. 




(3)![](https://cdn.discordapp.com/attachments/772737194845667342/783368741420793916/Domanenmodell_Bus.png)
(Link: https://cdn.discordapp.com/attachments/772737194845667342/783368741420793916/Domanenmodell_Bus.png)

(3) In diesem Modell haben wir uns kurz darum Gedanken gemacht, wie eigentlich das Fahren mit dem öffentlichen Personalnahverkehr, sprich Bus und Bahn abläuft. Der wichtigste Teil für uns ist hier farbig markiert. Wir wollen mit unserem System dem Benutzer mit Hilfe von gut geordneten und übersichtlichen Informationen dazu bringen das "Event", also die Benutzung eines Objekts des öffentlichen Personalnahverkehrs, zu starten. Es soll für den Benutzer möglichst einfach werden und eine Zeitersparnis bieten, damit dieser von der herkömmlichen Methode (auf teils unübersichtlichen Fahrplänen nachgucken und seine komplette Reise planen) absieht.


(4)![Modell_2](https://media.discordapp.net/attachments/772737194845667342/786580836597628978/Modell_v1_1.png?width=1048&height=676)
(Link: https://media.discordapp.net/attachments/772737194845667342/786580836597628978/Modell_v1_1.png?width=1048&height=676)

(4) Dieses Modell zeigt wo unser Web Service verortet ist, welcheanderen Web Services eingebunden sind und welche Schnittstellen genutzt werden.
Dieses Modell verdeutlicht vorallem das Zusammenspiel einzelner Domänen, ohne explizit auf eine spätere Implementierung einzelner Komponenten oder Klassen einzuegehen: Einzelne hier gezeigt Aspekte können später nicht berücksichtigt werden (z.B. das "Co-Leasing").