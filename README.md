# WärmeRadar für eHive

**0.1.0 · Stabile Version für eHive One**

WärmeRadar vergleicht den Stromverbrauch deiner Wärmepumpe mit der abgegebenen Wärme. Die App zeigt, wie viel Wärme du aus einer Kilowattstunde Strom erhältst, wie oft der Verdichter startet und wie lange er läuft. Die App liest die Wärmepumpe lokal aus. Nur während einer ausdrücklich gestarteten Kalibrierung stellt sie das Ableseintervall des Wärmelesers vorübergehend um.

Unter **Trends** wählst du den Zeitraum direkt am Diagramm. **Anlage** zeigt die Kennzahlen und die Kalibrierung. Im **Archiv** kannst du einzelne Ablesungen aufklappen. Über **Messquellen** erreichst du die Einstellungen.

Der zentrale Skin von SmartHub gilt auch für WärmeRadar. Über den Hell-/Dunkel-Schalter in SmartHub wechseln Dashboard, Diagramm und Einstellungen gemeinsam.

[Geräteprofile, Register und alle 36 evcc-Templates im Vergleich](GERAETE.md)

## Einrichtung

Wähle zuerst die Regelung und die Verbindung. CTC EcoLogic ist ein eHive-Profil, HeishaMon eine lokale Erweiterung für Panasonic. Die weiteren Profile basieren auf den Gerätefamilien in der evcc-Dokumentation. Du kannst auch alle Messpunkte manuell zuordnen.

**1 · Strom** und **2 · Wärme** verwenden jeweils eine Hauptquelle. Wähle zum Beispiel den evcc-Zähler für Strom und den Wärmeleser für Wärme. Alternativ kannst du die Werte aus einem passenden Geräteprofil wählen. Die von HeishaMon gelieferten Leistungen werden über die Zeit integriert und als Schätzung markiert. **3 · Temperatur und Status** ergänzt die Betriebsdaten unabhängig von der Wahl der Energiezähler.


1. Öffne in SmartHub unter Monitoring **WärmeRadar** und wähle **Einrichten**. Verwende den evcc-Zähler, der ausschließlich die Wärmepumpe erfasst. Prüfe, ob Heizstab und Nebenaggregate im Messumfang liegen. Ein evcc-Ladepunkt braucht dafür einen zugeordneten Energiezähler.
2. Trage die lokale IPv4-Adresse des Wärmelesers ein. Wähle T1, T2 oder T3 nach der Belegung deines Wärmemengenzählers. Wähle die abgegebene Wärme für denselben Anlagenteil wie beim Stromzähler. Der Leser muss über die lokale HTTP-Schnittstelle erreichbar sein. Seine Uhr muss stimmen.
3. Über **Werte prüfen** vergleichst du beide Stände mit den Anzeigen an den Zählern. Bei manchen Geräten wird die Wärmemenge nur in großen Schritten aktualisiert. Prüfe nach dem Speichern einen längeren Zeitraum.
4. Passe Ziel-Arbeitszahl und die Schwellen für das Ein- und Ausschalten an. Die Vorgaben sind Beispiele. Für eine Bewertung sind Betriebsart, Wetter und die Herstellerdaten deiner Anlage wichtig.
5. Ergänze bei Bedarf Sensoren. Ein Wechsel von Stromzähler, Leseradresse oder Wärmeregister startet eine eigene Messreihe.

## Strom und Heizstab

Für Wärmepumpe und Heizstab kannst du je einen eigenen Zähler aus evcc wählen. Alternativ erfasst WärmeRadar beide Werte über Modbus. Du brauchst dann pro Zähler die Register für die Leistung in Watt und den fortlaufenden Zählerstand in Kilowattstunden. Der Heizstabzähler ist optional.

- **Heizstab ist enthalten** gilt, wenn der Wärmepumpenzähler auch den Heizstab erfasst. Der Hauptzähler bestimmt den Verbrauch der gesamten Anlage. Für die Schätzung der Verdichterstarts zieht WärmeRadar die Leistung des Heizstabs ab.
- **Beide Verbräuche addieren** gilt für zwei getrennte Stromkreise. Für COP, Arbeitszahl, JAZ und Gesamtkosten zählt die Summe. Fehlt der separate Heizstabzähler, bleibt die betroffene Messung offen. Prüfe, ob der Wärmemengenzähler auch die Wärme des Heizstabs misst.

Ein Wechsel der Stromzähler oder ihrer Zuordnung beginnt eine eigene Messreihe. Eine Aktualisierung der App allein behält die Reihe bei.

## Messwerte zur Optimierung

Unter **Zusätzliche Sensoren → Messwert** wählst du den Messpunkt aus einem kompakten Dropdown. Halte den Mauszeiger kurz auf einem Eintrag, um die Erklärung zu lesen. Wo der Browser die Auswahlliste selbst steuert, stehen Hinweise zu einzelnen Optionen je nach System nur eingeschränkt zur Verfügung. Tippe auf das kleine **i** für die Erklärung des ausgewählten Werts. Auch bei Kennzahlen, Geräteprofilen und Einstellungen findest du solche Hinweise.

### Werte im Trend vergleichen

Klicke einen unterstrichenen Messwert an oder öffne **Trends → Messwerte**. Ein zweiter Klick entfernt die Auswahl. Der Browser merkt sich deine Auswahl auf diesem eHive. Die Aufzeichnung läuft unabhängig davon weiter.

- Orange Punkte markieren die gemessene Wärmeleistung. Die gestrichelte Linie schätzt den Verlauf zwischen zwei Ablesungen des Wärmelesers One. Mit einem passenden Durchfluss-Festwert ist bereits vor der nächsten Ablesung eine vorläufige Schätzung möglich. Beim Antippen siehst du, ob ein Wert gemessen oder geschätzt ist.
- Die Schätzung verteilt die gemessenen kWh auf die Verdichterlaufzeit. Dazu braucht sie Vorlauf und Rücklauf der Wärmepumpe, Verdichterstatus, Abtaustatus und Durchfluss. Fehlt ein Festwert, kann die App zwischen passenden Durchflusswerten des Wärmelesers einen gleichmäßigen Übergang annehmen. Bei wechselnder Pumpendrehzahl oder unterschiedlichen Messstellen kann die tatsächliche Leistung deutlich abweichen. Beim Abtauen und bei unzureichenden Daten bleiben Lücken. COP, Arbeitszahlen, Kosten und Archiv beruhen weiterhin auf den ursprünglichen Messungen.
- Vergleiche Temperaturen, Spreizungen, Durchfluss und COP auf derselben Zeitachse wie die Leistung. Die Diagramme verwenden je eine Skala pro Einheit. Beim Bewegen des Zeigers oder Antippen des Diagramms siehst du die Werte zum gewählten Zeitpunkt.
- Verdichter, Abtauung, Warmwasser und Heizstab erscheinen als Zeitbalken. Farbe steht für Aktivität, Grau für einen ausgeschalteten Zustand. Lücken bedeuten, dass ein Signal fehlt. Ohne direkte Verdichtermessung ist der Verlauf als Schätzung markiert.
- Die 24-Stunden-Ansicht zeigt Minutenwerte. Für 7 Tage werden Viertelstunden und für 30 Tage Stunden zusammengefasst. Kurven zeigen Mittelwerte. Ein einzelner aktiver Zustand markiert bereits das zugehörige Zeitfenster. Das Archiv enthält die ursprünglichen Messungen.
- Verfügbar sind Messgrößen mit Daten im gewählten Zeitraum. Die Spreizung setzt Vor- und Rücklauf im selben Messpunkt voraus. Die Anzeige unter dem Trend trennt den letzten Wärmezählerstand von der Wärme im gewählten Zeitraum.

### Auf dem eHive kalibrieren

Öffne **Durchfluss kalibrieren → 24 Stunden starten**. Dafür müssen ein Wärmeleser One mit Intervallsteuerung im Automatikmodus sowie ein Geräteprofil mit Vorlauf, Rücklauf, Verdichter, Abtauen und Warmwasser eingerichtet sein. Der eHive übernimmt die Messung. Der Browser kann geschlossen werden. Häufigere Ablesungen belasten die Zählerbatterie. Starte die Kalibrierung gezielt und lass den eHive eingeschaltet.

- Der eHive prüft den Betriebszustand etwa alle fünf Sekunden. Der Wärmeleser liest alle fünf Minuten. Bei Abtaubeginn wechselt er auf eine Minute. Nach der ersten frischen Ablesung nach dem Ende oder spätestens 90 Sekunden danach kehrt er zum Fünf-Minuten-Intervall zurück. Die Kurzabfrage ist je Vorgang auf 15 Minuten und insgesamt auf 20 Vorgänge begrenzt. Die tatsächliche Häufigkeit hängt vom Zähler ab.
- Die Tabelle zeigt Temperaturen und Spreizung beider Quellen, Zeitversatz und Durchfluss. Bei der CTC ist die Ladepumpenstufe separat sichtbar, sofern das entsprechende Register aktiv ist. Die Vergleichsleistung verwendet die Spreizung der Wärmepumpe und den gemessenen Durchfluss des Zählers. Sie dient ausschließlich dem Vergleich.
- Werte mit mehr als zehn Sekunden Zeitversatz bleiben ungepaart. Für die Richtwerte zählen stabile Abschnitte ab 90 Sekunden, beim Abtauen ab zehn Sekunden mit negativer WP-Spreizung. Die App gruppiert nach Betriebsart und Pumpenstufe. Mindestens drei Werte aus zwei Phasen und eine Spanne bis 15 % des Medians ergeben einen Richtwert. Prüfe den Vorschlag vor der Übernahme in die Festwerte. Eine variable Pumpenstufe kann unterschiedliche Durchflüsse erfordern.
- **CSV** exportiert die Messpaare. **Abtauverlauf als CSV** enthält die WP-Werte rund um die Übergänge. Das Messarchiv bleibt getrennt. Die letzte Kalibrierung bleibt auf dem eHive gespeichert, bis du eine neue startest.
- **Beenden** oder das Zeitlimit lösen die Rückstellung aus. Eine fremde Intervalländerung bleibt erhalten. Bei einem Verbindungsfehler versucht die App die Rückstellung erneut. Prüfe nach einem längeren Ausfall den Automatikmodus am Leser. Vor der Deinstallation zuerst die Messung beenden.

### Durchfluss je Betriebsart

Unter **Einstellungen → Temperatur und Status → Durchfluss je Betriebsart** kannst du für Heizen, Warmwasser, Abtauen und Frostschutz getrennte Werte in l/h eintragen. Lass unbekannte Felder leer. Ein Messwert hat immer Vorrang, auch bei 0 l/h. Prozentwerte der Pumpe ergeben keinen verlässlichen Durchfluss. Bei CTC kannst du die Frostschutzstufe in Prozent zur Erkennung angeben. Bei anderen Anlagen kannst du die Statussignale über Modbus zuordnen.

Die Festwerte gelten ab dem Speichern. Bei Heizen und Warmwasser dienen sie zusammen mit der Spreizung zur Schätzung der Wärmeleistung. Bei Frostschutz und Abtauen wird nur der Durchfluss angezeigt. Die Schätzung ist im Trend gestrichelt und ändert weder Zählerstände noch COP, Arbeitszahlen oder Kosten. Im Archiv steht der verwendete Festwert in einer eigenen Spalte.

Liefert der Wärmeleser einen Volumenzähler, zeigt WärmeRadar nach zwei unterschiedlichen Ablesungen den mittleren Durchfluss im letzten vollständigen Intervall. Er umfasst auch Stillstand und andere Betriebsarten. Für den Heizbetrieb eignet sich ein separat abgelesener Wert während einer stabilen Heizphase.

**Durchfluss Wärmepumpe** zeigt die Wassermenge in l/min und l/h. Prüfe, ob der Wärmemengenzähler im Wärmepumpenkreis sitzt. Ein Zähler hinter einem Pufferspeicher kann einen anderen Durchfluss messen. WärmeRadar liest den Wert automatisch aus dem Wärmeleser One, sofern er verfügbar ist. Ein aktivierter Durchfluss aus dem Geräteprofil oder einem eigenen Modbus-Sensor ersetzt ihn. Bei älteren Ablesungen stehen der Zeitpunkt und „zuletzt“ am Wert. Ein fehlender Messwert bleibt offen.

Die Temperaturansicht zeigt die Wärmepumpe und bis zu acht Heizkreise. Ordne jedem Heizkreis unter **Zusätzliche Sensoren** seine Vor- und Rücklauffühler zu. Die Spreizung ist Vorlauf minus Rücklauf in Kelvin. Ältere Wärmeleser-Temperaturen werden mit ihrer Ablesezeit angezeigt. Für außen verwendet WärmeRadar zuerst den zugeordneten Fühler, sonst die Außentemperatur aus evcc. Für innen wählst du den Fühler im Referenzraum.

**Abtauen** benötigt ein Zustandssignal der Wärmepumpe, zum Beispiel ein Modbus-Register. Verwende den aktiven Rohwert aus der Herstellerdokumentation. Gezählt werden beobachtete Wechsel von inaktiv zu aktiv. Laufende Abtauungen am Anfang des Zeitfensters erzeugen keinen erfundenen Start. Fehlende Messzeiten zählen nicht als Stillstand.

## Zusätzliche Messwerte

- **Shelly The Pill** liefert Temperaturen über die lokale RPC-Schnittstelle. Gib für jeden Fühler seine Komponenten-ID ein, etwa 100 für `temperature:100`. Die Vorabversion unterstützt Geräte ohne HTTP-Anmeldung.
- **Modbus TCP** liest Holding- oder Input-Register direkt am Gerät. Gib die tatsächliche Registeradresse ab null, Unit-ID, Typ, Wortreihenfolge und Skalierung aus der Herstellerdokumentation an. Ein Rohwert von 235 mit Faktor 0,1 ergibt 23,5 °C. Bei einem Zustand kann ein bestimmter aktiver Rohwert vorgegeben werden.
- **Modbus RTU direkt** nutzt HiveBus und den freien RS485-Anschluss am eHive. Gib Baudrate, Parität, Stopbits und Unit-ID an. Bei einem belegten Anschluss verweigert HiveBus die Abfrage. Auf demselben Bus darf nur ein Master aktiv sein.
- **Modbus TCP über evcc** und **Modbus RTU über evcc** nutzen den lokalen TCP-Port des eingerichteten evcc-Modbusproxys. Passende Ports werden angeboten, wenn evcc sie meldet. Bei genau einem passenden Port wird dieser vorausgewählt. Prüfe die Zuordnung vor dem Speichern. Der serielle Bus bleibt bei evcc. Für den Proxy ist `readonly: deny` empfohlen. WärmeRadar ändert die evcc-Konfiguration nicht.

Ein externer Fühler ersetzt den jeweiligen Messwert in der Anzeige. Die gewählte Wärmequelle bleibt dabei unverändert.

## Bewertung verstehen

Die Karte **Wärmeausbeute** zeigt den Anteil der benötigten Messdaten für die gewählten 24 Stunden, 7 oder 30 Tage. Der Balken richtet sich nach dem am wenigsten erfüllten Kriterium. Für 24 Stunden sind 16 Stunden und 48 Minuten gemeinsame Messzeit nötig. Sind Stromverbrauch und Wärmezähleranstiege bereits ausreichend, ergeben 8 Stunden und 24 Minuten gemeinsame Messzeit genau 50 %. Wenn der Wärmezähler nur selten sendet, kann sich der Balken in größeren Schritten bewegen. Bei einer Messlücke, einem Zählersprung oder unplausiblen Werten erklärt die Karte, warum die Bewertung auch bei vollständiger Messmenge pausiert.

- Der momentane **COP** ist das Verhältnis der aktuell gemessenen Leistungen während des Betriebs. Der angezeigte Wert hängt von der Zählerabgrenzung ab. Fehlt die Wärmeleistung, bleibt er offen. Beim Abtauen kann die Wärmeleistung negativ werden.
- Die **Arbeitszahl** nutzt die Zählerdifferenzen zwischen zwei tatsächlichen Wärmeablesungen mit höchstens acht Stunden Abstand. Die Strommessung darf jeweils maximal 90 Sekunden abweichen. Ältere Wärmeleistungen bleiben für den COP ausgeblendet. Sie wird für die vergangenen 24 Stunden, 7 oder 30 Tage angezeigt. Eine Einordnung erfolgt erst bei 70 % Zeitabdeckung, mindestens 2 kWh Strom und drei positiven Wärmezählerschritten. Unter 80 % des eingestellten Ziels gilt die Ausbeute als niedrig. Die Hinweise sind Orientierungshilfen. Warmwasserbereitung und Heizbetrieb gehen gemeinsam ein.
- Die **JAZ** bezieht sich auf die letzten 365 Tage. Sie erfordert gültige Zählerstände an beiden Grenzen. Ausfälle bis 24 Stunden können die kumulativen Zähler überbrücken. Erkannte Rücksetzungen, Gerätewechsel und längere Ausfälle verhindern eine Bewertung.
- **Takten** bedeutet häufiges Ein- und Ausschalten des Verdichters. Die App bevorzugt ein direktes Verdichtersignal. Andernfalls schätzt sie den Zustand anhand von zwei aufeinanderfolgenden Leistungsmessungen. Kurze Ereignisse können bei einem Minutenintervall fehlen. Bei mindestens 80 % Beobachtungszeit gibt es einen Hinweis oberhalb von drei Starts pro Stunde oder ab 50 % kurzen Läufen bei mindestens vier vollständigen Takten. Der Grenzwert für Starts pro Stunde und die Dauer eines Kurzlaufes sind einstellbar.
- Die Kosten sind eine Schätzung zum jeweiligen evcc-Netzbezugspreis. Der Stromverbrauch jeder Messminute wird mit dem damals gültigen Preis bewertet. Bei einem Tarifwechsel innerhalb der Minute erfolgt die Aufteilung zeitanteilig. Fehlende Preise werden nur aus den passenden historischen evcc-Zeitfenstern ergänzt. Ansonsten bleibt die Kostensumme offen. Eigenverbrauch und Speicherstrom werden nicht gesondert bewertet.

- Die **Spreizung** der Wärmepumpe ist die Differenz zwischen Vorlauf und Rücklauf. Für das Urteil zählen mindestens 30 Wertepaare nach jeweils fünf Minuten durchgehendem Betrieb. Der Median begrenzt den Einfluss einzelner Ausreißer. Erkannte Warmwasser-, Abtau- und Heizstabphasen entfallen. Fehlen Verdichter-, Warmwasser- oder Abtausignal, markiert die App die Einordnung als Schätzung. 3 bis 7 K sind ein einstellbarer Beispielbereich für den Heizbetrieb. Die Auslegung deiner Anlage und die Vorgaben des Herstellers haben Vorrang.

## Messarchiv und USB-Stick

Unter **Archiv · 1 Jahr** öffnest du die Minutenwerte eines Tages. Über das Datum oder die Pfeile erreichst du frühere Messtage. Über **CSV** kannst du den ausgewählten Tag exportieren. Nach einem Zählerwechsel zeigt **Auch frühere Messreihen anzeigen** die alten Zuordnungen mit eigener Reihennummer an. Für die laufende Bewertung werden die Reihen getrennt gehalten.

- **USB-Archiv aktiv** bedeutet, dass WärmeRadar den von SmartHub eingebundenen Stick verwendet. Die Daten liegen im Ordner `waermeradar`. Die App bewahrt bis zu 400 Tage auf und zeigt die letzten 365 Tage im Archiv. Nutze zum Auswerfen die Funktion von SmartHub.
- **Kein USB-Archiv** bedeutet, dass die App vorübergehend bis zu 4.320 Messpunkte im Arbeitsspeicher behält. Bei einer Messung pro Minute entspricht das etwa drei Tagen. Danach werden die ältesten Werte überschrieben. Ungesicherte Werte gehen beim Neustart des eHive verloren. Wird der Stick rechtzeitig wieder verbunden, übernimmt die App die gepufferten Messungen.
- Bei einer Aktualisierung ab RC5 werden die vorhandenen Messungen aus dem bisherigen lokalen Speicher übernommen. Die alte Datenbank bleibt erhalten. Einstellungen und die Zuordnung zum Archiv liegen auf dem eHive. Verwende weiterhin denselben Stick. Der Datenträger wird weder formatiert noch neu partitioniert.

## Installation

Öffne in SmartHub den **App Store**, wähle unter **Monitoring** die App **WärmeRadar** und klicke auf **Installieren**. Wenn der Eintrag fehlt, aktualisiere SmartHub auf Version 1.1.97 oder neuer. Der Dienst lauscht lokal auf Port 3037. Die Oberfläche erreichst du über `/apps/waermeradar/`.

Für die manuelle Installation kannst du als Administrator den geprüften [Installer](install.sh) verwenden.

```sh
bash install.sh --check --stable
bash install.sh --stable
```

Das Paket benötigt `bindfs` für das USB-Archiv. Bei der Deinstallation bleiben Daten und Einstellungen erhalten. Der Zugriff auf die App richtet sich nach dem Zugang zu SmartHub. Verwende ein vertrauenswürdiges Netz.

## Schnittstellen

[Wärmeleser und lokaler Referenzclient](https://github.com/nineti-GmbH/energieleser.py) · [evcc-Messwerte](https://docs.evcc.io/en/reference/state/) · [evcc-Modbusproxy](https://docs.evcc.io/de/reference/configuration/modbusproxy/) · [Shelly-Temperaturen](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/Temperature/)

© eHive. Alle Rechte vorbehalten.
