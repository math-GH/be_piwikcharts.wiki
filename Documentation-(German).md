Hilfe/Forum: 	https://community.contao.org/de/showthread.php?34266-be_piwikcharts-Besucherstatistiken-aus-Matomo-im-Backend-anzeigen

Anmerkung: 	English translation also available. See International Contao Forum: https://community.contao.org/en/showthread.php?22615-be_piwikcharts-Stats-visitors-from-Matomo-shown-in-Contao-Backend

# Vorausssetzungen
* Eine Matomoinstalliation (Download von https://matomo.org)
* Installation der Erweiterung be_piwikcharts

# Ziele der Erweiterung
* im Backend eine Auswahl an Besucher-Statistiken bereit stellen

# Funktionen
![grafik](https://user-images.githubusercontent.com/1645099/104857040-15832180-5916-11eb-8f15-8984678b16dd.png)


## Statistiken
Folgende Statistiken werden im Standard-Template angezeigt:
* Anzahl Besucher in den letzten 30 Minuten
* Anzahl Besucher in den letzten 24 Stunden
* Anzahl Besucher (täglich) [Linien-Diagramm]
* Anzahl Besucher (monatlich) [Linien-Diagramm]
* Besuchszeiten (Serverzeit) (stündlich, Daten der letzten 30 Tage) [Balkendiagramm]
* Besucherwochentage (Daten der letzten 30 Tage) [Balkendiagramm]
* Browser (Daten der letzten 30 Tage) [Balkendiagramm]
* Herkunft der Besucher (Daten der letzten 30 Tage) [Balkendiagramm]
* Suchwörter (Daten der letzten 30 Tage) [Tabelle]
* Herkunft-Webseite der Besucher (Daten der letzten 30 Tage) [Tabelle]
* Häufigsten Seiten (Daten der letzten 30 Tage) [Tabelle]
* Downloads (Daten der letzten 30 Tage) [Tabelle]

## weitere Funktionen
* Auf der Startseite des Backends können eine kleine Auswahl an Statistiken optional angezeigt werden. (in Contao 4 aktuell nicht möglich)
* Link "OptOut": setzt einen Cookie um eigene Besuche nicht in der Statistik zu erfassen.
* Link "drucken": Die angezeigten Statistiken können ausgedruckt werden.
* Auto-Login: Auto-Login-Daten (Username + Passwort) für den Login in den Matomo-Server können (optional) hinterlegt werden

# Einstellungen
Einen neuen Nutzer anlegen (Name: z.B. "statistik"). NICHT den bereits vorhandenen User anonymous nutzen.
![grafik](https://user-images.githubusercontent.com/1645099/104857208-25e7cc00-5917-11eb-97b9-9222d1328e45.png)
![grafik](https://user-images.githubusercontent.com/1645099/104857190-fcc73b80-5916-11eb-97e7-6c0678b04a90.png)

Dann als dieser neue Nutzer einloggen und das Token generieren:
Einstellungen -> Persönlich -> Sicherheit
![grafik](https://user-images.githubusercontent.com/1645099/104857101-8591a780-5916-11eb-834e-c7722b1f9d99.png)
Token kopieren (er wird danach nie wieder angezeigt)
![grafik](https://user-images.githubusercontent.com/1645099/104857150-c4276200-5916-11eb-8799-c32fdd3afc98.png)

# Einstellungen alt (Piwik)
## Matomo-Installation
Um die Statistiken von außerhalb aufrufen zu können wird eine Zugriffsberechtigung auf die API von Matomo benötigt. Der Zugriff ist mit dem anonymous-User möglich als auch mit einem extra angelegten User. Die Benutzer werden in Matomo unter "Einstellungen" (rechts oben), Reiterseite "Benutzer" verwaltet:

![](https://user-images.githubusercontent.com/1645099/89329849-b09d7d00-d68f-11ea-955b-4cb33e95b74c.png)

Der anonymous-User hat in der Standardeinstellung keine Zugriffsrechte (erkennbar an dem grünen Punkt unter "Kein Zugriff" und dem roten Punkt unter "Ansicht") und müsste aktiviert werden (auf den roten Punkte unter "Ansicht" klicken, so dass es ein grüner Punkt wird). Vorteil des anonymous-User: es wird kein vertraulicher Auth-Token benötigt. Nachteil: Der anoynomous-User ist allgemein bekannt. Nach der Aktivierung kann jeder (auch Unberechtigte) auf die Statistiken zugreifen.

Empfohlener Weg: Neuen Matomo-User anlegen. Der User-Name und das dazugehörige Passwort können beliebig komplex sein. User-Name und Passwort werden nicht weiter benötigt. Der Auth-Token wird automatisch generiert und sollte nicht öffentlich verwendet werden.

## Backend Contao
* Die Einstellungen für die Erweiterung findet man unter "System"->"Einstellungen" im Abschnitt "Matomo-Statistiken"

![](https://user-images.githubusercontent.com/1645099/89329769-8c41a080-d68f-11ea-9b42-920be616a44d.jpg)

* Notwendige Daten
** URL: Webadresse zur Matomo-Installation (z.B. http://demo.piwik.org)
** SiteID: Seiten-ID aus der Matomo-Installation (z.B. 3)
** AuthCode: Autentifkations-Code/token_auth (z.B. "anonymous" oder "1d4213570c35ab0fd1a26b1e0285fe0b")


Wenn Informationen fehlen, so werden automatisch die Verbindungsdaten zur Demo-Statistik von Matomo (http://demo.piwik.org) verwendet.

# weitere Statistiken anzeigen=
Es ist relativ einfach möglich weitere Statistiken anzeigen zu lassen bzw. Statistiken aus der Übersicht heraus zu nehmen. Dazu muss das Template "be_piwikcharts" bearbeitet werden (Backend: "Layout" -> "Templates").

## neue Grafik
Die Methode "printChart()" (Klasse "bepiwikcharts") wird benötigt:

printChart( $graphType, $apiModule, $period, $date, $width, $height, $scale, $apiAction, $additional )
* $graphType = Grafentyp: 'evolution' (Liniendiagramm), 'horizontalBar' (horizontales Balkendiagramm), 'verticalBar' (Balkendiagramm) and 'pie' (2D Kreisdiagramm)
* $apiModule = Bezeichnung Matomomodul (z.B. Besucherverlauf: 'VisitsSummary')
* $period = kleinstes Intervall ('day', 'week', 'month', 'year', 'range')
* $date = untersuchtes Datum/Zeitintervall ('today', 'yesterday','previous30','YYYY-MM-DD%2CYYYY-MM-DD')
* $width, $height = Breite, Höhe der zu generierenden Grafik
* $scale = Skalierung in Prozent (z.B. 80 erzeugt ein Antialiasing)
* $apiAction = abhängig von $apiModule
* $additional = (optionaler Parameter) für weitere API-Parameter. Muss mit & beginnen. Schema: '&parameter=wert'


So kann ein Graf erstellt und in das Template eingebaut eingebaut werden, der die Besucheranzahl der letzten 30 Wochen anzeigt. Die Grafik wird breit wie die Seite und die Linie in grün dargestellt:

```<source lang="php">
<?php
$bepiwikchart = new bepiwikcharts();
echo $bepiwikchart->printChart( "evolution", "VisitsSummary", "week", "previous30", 813, 100, 80, "get", "&colors=,,00ff00" );
?>
</source>
```
