# WärmeRadar für eHive

**0.1.0-rc.3 · Vorabversion für ARM64-Testgeräte**

WärmeRadar vergleicht den Stromverbrauch deiner Wärmepumpe mit der abgegebenen Wärme. Die App zeigt, wie viel Wärme du aus einer Kilowattstunde Strom erhältst, wie oft der Verdichter startet und wie lange er läuft. Sie liest lokal und sendet keine Stellbefehle.

Der zentrale Skin von SmartHub gilt auch für WärmeRadar. Über den Hell-/Dunkel-Schalter in SmartHub wechseln Dashboard, Diagramm und Einstellungen gemeinsam.

## Einrichtung

1. Öffne in SmartHub unter Monitoring **WärmeRadar** und wähle **Einrichten**. Verwende den evcc-Zähler, der ausschließlich die Wärmepumpe erfasst. Prüfe, ob Heizstab und Nebenaggregate im Messumfang liegen. Ein evcc-Ladepunkt braucht dafür einen zugeordneten Energiezähler.
2. Trage die lokale IPv4-Adresse des Wärmelesers ein. Wähle T1, T2 oder T3 nach der Belegung deines Wärmemengenzählers. Wähle die abgegebene Wärme für denselben Anlagenteil wie beim Stromzähler. Der Leser muss über die lokale HTTP-Schnittstelle erreichbar sein. Seine Uhr muss stimmen.
3. Über **Werte prüfen** vergleichst du beide Stände mit den Anzeigen an den Zählern. Bei manchen Geräten wird die Wärmemenge nur in großen Schritten aktualisiert. Prüfe nach dem Speichern einen längeren Zeitraum.
4. Passe Ziel-Arbeitszahl, Strompreis und die Schwellen für das Ein- und Ausschalten an. Die Vorgaben sind Beispiele. Für eine Bewertung sind Betriebsart, Wetter und die Herstellerdaten deiner Anlage wichtig.
5. Ergänze bei Bedarf Sensoren. Ein Wechsel von Stromzähler, Leseradresse oder Wärmeregister startet eine eigene Messreihe.

## Zusätzliche Messwerte

- **Shelly The Pill** liefert Temperaturen über die lokale RPC-Schnittstelle. Gib für jeden Fühler seine Komponenten-ID ein, etwa 100 für `temperature:100`. Die Vorabversion unterstützt Geräte ohne HTTP-Anmeldung.
- **Modbus TCP** liest Holding- oder Input-Register direkt am Gerät. Gib die tatsächliche Registeradresse ab null, Unit-ID, Typ, Wortreihenfolge und Skalierung aus der Herstellerdokumentation an. Ein Rohwert von 235 mit Faktor 0,1 ergibt 23,5 °C. Bei einem Zustand kann ein bestimmter aktiver Rohwert vorgegeben werden.
- **Modbus RTU** läuft über einen bereits eingerichteten evcc-Modbusproxy auf demselben eHive. Wähle den Proxy und dessen TCP-Port. Der serielle Bus bleibt bei evcc. Für den Proxy ist `readonly: deny` empfohlen. WärmeRadar ändert die evcc-Konfiguration nicht.

Ein externer Fühler ersetzt den jeweiligen Messwert in der Anzeige. Die Wärmemenge kommt weiterhin vom Wärmemengenzähler.

## Bewertung verstehen

- Der momentane **COP** ist das Verhältnis der aktuell gemessenen Leistungen während des Betriebs. Der angezeigte Wert hängt von der Zählerabgrenzung ab. Fehlt die Wärmeleistung, bleibt er offen. Beim Abtauen kann die Wärmeleistung negativ werden.
- Die **Arbeitszahl** nutzt die Zählerdifferenzen zwischen zwei tatsächlichen Wärmeablesungen mit höchstens acht Stunden Abstand. Die Strommessung darf jeweils maximal 90 Sekunden abweichen. Ältere Wärmeleistungen bleiben für den COP ausgeblendet. Sie wird für die vergangenen 24 Stunden, 7 oder 30 Tage angezeigt. Eine Einordnung erfolgt erst bei 70 % Zeitabdeckung, mindestens 2 kWh Strom und drei positiven Wärmezählerschritten. Unter 80 % des eingestellten Ziels gilt die Ausbeute als niedrig. Die Hinweise sind Orientierungshilfen. Warmwasserbereitung und Heizbetrieb gehen gemeinsam ein.
- Die **JAZ** bezieht sich auf die letzten 365 Tage. Sie erfordert gültige Zählerstände an beiden Grenzen. Ausfälle bis 24 Stunden können die kumulativen Zähler überbrücken. Erkannte Rücksetzungen, Gerätewechsel und längere Ausfälle verhindern eine Bewertung.
- **Takten** bedeutet häufiges Ein- und Ausschalten des Verdichters. Die App bevorzugt ein direktes Verdichtersignal. Andernfalls schätzt sie den Zustand anhand von zwei aufeinanderfolgenden Leistungsmessungen. Kurze Ereignisse können bei einem Minutenintervall fehlen. Bei mindestens 80 % Beobachtungszeit gibt es einen Hinweis oberhalb von drei Starts pro Stunde oder ab 50 % kurzen Läufen bei mindestens vier vollständigen Takten. Die Dauer eines Kurzlaufes ist einstellbar.
- Die Kosten sind eine Schätzung mit dem gewählten Strompreis. Sie berücksichtigen keine Tarifwechsel oder PV-Anteile.

## Testinstallation

Im SmartHub-Appstore mit dem Eintrag aus [apps.yaml](apps.yaml) die Vorabversion auswählen. Auf älteren Testständen muss der Katalogeintrag separat bereitgestellt werden. Das Debian-Paket selbst ändert keine SmartHub-Dateien. Der Dienst lauscht lokal auf Port 3037. Die Oberfläche ist über `/apps/waermeradar/` erreichbar.

Alternativ als Administrator auf dem Testgerät nach Prüfung des Installers

```sh
bash install.sh --check --tag v0.1.0-rc.3
bash install.sh --tag v0.1.0-rc.3
```

Die Messwerte bleiben für bis zu 400 Tage lokal unter `/var/lib/waermeradar`. Bei der Deinstallation bleiben Daten und Einstellungen erhalten. Der Zugriff auf die App richtet sich nach dem Zugang zu SmartHub. Verwende ein vertrauenswürdiges Netz.

## Schnittstellen

[Wärmeleser und lokaler Referenzclient](https://github.com/nineti-GmbH/energieleser.py) · [evcc-Messwerte](https://docs.evcc.io/en/reference/state/) · [evcc-Modbusproxy](https://docs.evcc.io/de/reference/configuration/modbusproxy/) · [Shelly-Temperaturen](https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/Temperature/)

© eHive. Alle Rechte vorbehalten.
