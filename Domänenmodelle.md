(1)![erstmals finales Domänenmodell](https://cdn.discordapp.com/attachments/772737194845667342/785521469912121354/Untitled_Diagram.png)



(1) Dieses Modell ist kein reines Domänenmodell. Es legt eher den Fokus auf die Verortung unseres Services im System der Web Services, die in unserem Projekt eingebunden sind. Wir haben uns (vorerst) gegen dieses Modell entschieden, weil uns die Dokumentation zur BlaBlaCar API ( ) fehlt. Diese haben wir bei BlaBlaCar angefragt, aber haben bis dato keine Antwort erhalten. Wir können daher nicht abschätzen, welche Optionen uns die API bieten könnte und ob die Realisierung unserer Konzepts damit sicher gestellt wäre.
Als weiteren Grund, nicht die API von BlaBlaCar zu verwenden, ist die undurchsichtige Verwaltung der User Accounts. Ein User müsste demnach, so die Hypothese, einen Account mit BlaBlaCar und mit unserem Service verknüpfen. Dies würde zu einer Redundanz der Daten führen.

In diesem Modell sind die einzelnen Service Provider noch nicht spezifiziert, sondern besitzen nur einen allgemeinen Bezeichner, der die Domäne benennt. 
