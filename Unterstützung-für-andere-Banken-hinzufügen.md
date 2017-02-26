Die Unterstützung für andere Banken kann von interessieren Personen hinzugefügt werden.

# Daten
Um an die Depot-Daten zu gelangen, gibt es mehrere Wege:

## API-Schnittstelle nutzen
Dies ist der bevorzugte Weg. Leider steht die API-Dokumentation fast immer nicht zur Verfügung und man sie selber herausfinden.
Ein guter Startpunkt ist, falls vorhanden, die APP der jeweiligen Bank. Hierzu belauscht man die Kommunikation zwischen APP und Bank mit Hilfe eines Proxys. [Burp](https://portswigger.net/burp/) sei hier als beispielhafter Vertreter von geeigneten Proxys genannt. Da die Kommunikation über HTTPS läuft, muss auf dem Handy das jeweilige Zertifikat des Proxys installiert werden ([Erklärung für Burp](https://support.portswigger.net/customer/portal/articles/1783075-installing-burp-s-ca-certificate-in-your-browser). Aus diesen Daten müssen anschließend die relevanten Informationen extrahiert werden. Als Beispiel sei auf [CortalConsorsMitHBCI.java](https://github.com/littleyoda/hibiscus.depotviewer/blob/master/src/de/open4me/depot/abruf/impl/CortalConsorsMitHBCI.java) und [CortalConsorsMitHBCIJSONWrapper.java](https://github.com/littleyoda/hibiscus.depotviewer/blob/master/src/de/open4me/depot/abruf/impl/CortalConsorsMitHBCIJSONWrapper.java) verwiesen.

## HTML-Parsen
Für das Parsen von HTML Seiten steht [http://htmlunit.sourceforge.net/](HTMLUnit) plattformübergreifend zur Verfügung.

# Entwicklungsumgebung
Für die Einrichtung von Eclipse für Hibiscus/Jameica  gibt es auf der [Projektwebseite](https://www.willuhn.de/wiki/doku.php?id=develop:eclipse) eine gute Anleitung.
Anschließend muss man die Sourcen von Depotviewer analog hinzufügen.