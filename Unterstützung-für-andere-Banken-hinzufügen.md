Die Unterstützung für andere Banken kann von interessieren Personen hinzugefügt werden.

# Daten
Um an die Depot-Daten zu gelangen, gibt es mehrere Wege:

## API-Schnittstelle nutzen
Dies ist der bevorzugte Weg. Leider steht die API-Dokumentation nicht zur Verfügung und man sie selber erforschen.
Ein Stadtpunkt ist, falls vorhanden, die APP der jeweiligen Bank. Hierzu belauscht man die Kommunikation zwischen APP und Bank mit Hilfe eines Proxys. [Burp](https://portswigger.net/burp/) sei ihr als beispielhafter Vertreter von geeigneten Proxys genannt. Da die Kommunikation über HTTPS geht, muss auf dem Handy das jeweilige Zertifikat des Proxys installiert werden ([Erklärung für Burp](https://support.portswigger.net/customer/portal/articles/1783075-installing-burp-s-ca-certificate-in-your-browser). Aus diesen Daten müssen anschließend die relevanten Informationen extrahiert werden. Als Beispiel sei auf [https://github.com/littleyoda/hibiscus.depotviewer/blob/master/src/de/open4me/depot/abruf/impl/CortalConsorsMitHBCI.java](CortalConsorsMitHBCI.java) und [https://github.com/littleyoda/hibiscus.depotviewer/blob/master/src/de/open4me/depot/abruf/impl/CortalConsorsMitHBCIJSONWrapper.java](CortalConsorsMitHBCIJSONWrapper.java) verwiesen.

## HTML-Parsen
Für das Parsen von HTML Seiten steht [http://htmlunit.sourceforge.net/](HTMLUnit) plattformübergreifend zur Verfügung.

# Entwicklungsumgebung
Für die Einrichtung von Eclipse für Hibiscus/Jameica  gibt es auf der [https://www.willuhn.de/wiki/doku.php?id=develop:eclipse](Projektwebseite) eine gute Anleitung.
Anschließend muss man die Sourcen von Depotviewer analog hinzufügen.