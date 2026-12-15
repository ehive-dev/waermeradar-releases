# Welche Wärmepumpe liefert welche Werte?

Stand 15. Dezember 2026 · WärmeRadar 0.1.0-rc.11

Unter **Einstellungen → Wärmepumpe und Regelung** lassen sich sechs Profile oder eine manuelle Einrichtung auswählen. Ein Profil ist eine Vorauswahl für einen bestimmten Regler und eine bestimmte Schnittstelle. Prüfe während der Inbetriebnahme mit **Werte prüfen**, ob die Werte zum Display passen. Ein in evcc unterstütztes Heizgerät kann steuerbar sein, obwohl es keinen einzigen der benötigten Wärmezählerstände bereitstellt.

## Entscheidung in drei Schritten

1. **Strom.** Nutze möglichst einen eigenen evcc-Zähler für die Wärmepumpe. Ein direkt gelesener Modbus-Zähler oder die interne Gerätemessung können ihn ersetzen. Bei einem zweiten Zähler für den Heizstab festlegen, ob dessen Strom im Hauptzähler enthalten ist. Ein reiner Sollwert oder die Ladeenergie einer Sitzung reicht für die Arbeitszahl nicht aus.
2. **Wärme.** Wähle genau eine Quelle. Ein vorhandener Wärmemengenzähler über Wärmeleser One oder Modbus ist für die Anlagenbilanz vorzuziehen. Die alternative Gerätemessung erscheint nur bei passenden Profilen. Wird diese gewählt, liest die App den Wärmeleser nicht ab. Auch der momentane COP bezieht seine Wärmeleistung aus derselben Quelle. Bei einer reinen Energiemessung bleibt der Live-COP offen.
3. **Temperatur und Status.** Aktiviere die tatsächlich angeschlossenen Messpunkte. Für diese darf das Gerät ergänzend zum Wärmeleser verwendet werden. Ein externer Fühler ersetzt den jeweiligen Profilwert. Bei fehlender Innenmessung bleibt die Anzeige offen. Für die Abtauanalyse braucht die App ein geeignetes Statussignal.

## Profile in WärmeRadar

| Regelung | 1 · Strom vom Gerät | 2 · Wärme vom Gerät | 3 · Temperatur und Status |
|---|---|---|---|
| CTC EcoLogic M/L | Externer Zähler | Externer Wärmemengenzähler | WP-Vorlauf und Rücklauf, außen, Raum 1, bis zu vier Heizkreisvorläufe, B7, Verdichter, Abtauen, Warmwasser, Heizstab |
| Panasonic Aquarea über HeishaMon | Aus Leistung geschätzt | Aus Leistung geschätzt | WP-Vorlauf und Rücklauf, außen, Bedienteil, zwei Zonenvorläufe, Durchfluss, Verdichter, Abtauen, Warmwasser, interner Heizstab |
| Lambda oder Zewotherm EU-L ab 1.1.3 | Umrichterleistung und Energiezähler | Wärmeleistung und Wärmemenge | WP-Vorlauf und Rücklauf, außen, Raum, bis zu acht Heizkreispaare, Durchfluss, Verdichter, Abtauen, Warmwasser, Heizstab |
| NIBE SMO S40 mit S2125 oder F2120, erste Außeneinheit | Bedingt, Register 2305 und 3823 prüfen | Externer Wärmemengenzähler | WP-Vorlauf und Rücklauf, außen, Raum, externer Vorlauf und Rücklauf, Verdichter, aktives oder passives Abtauen, Warmwasser |
| Stiebel Eltron ISG WPMsystem | Externer Zähler | Gesamtwärme Heizen und Warmwasser inklusive Nachheizung, ohne Live-Leistung | WP-Vorlauf und Rücklauf, außen, Raum, Heizkreise 1 und 2, Verdichter, Abtauen, Warmwasser und Nachheizung |
| iDM Navigator 2.0 | Externer Zähler | Externer Wärmemengenzähler | WP-Vorlauf und Rücklauf, außen, Raum A, Vorlauf A bis G, Abtauen, Warmwasser |

Bei Geräten an evcc den freigegebenen [evcc-Modbusproxy](https://docs.evcc.io/de/reference/configuration/modbusproxy/) nutzen. Der lokale Port muss eingerichtet sein. WärmeRadar richtet ihn nicht automatisch ein. Bei separaten Geräten kann TCP direkt gewählt werden. Direkte RTU-Abfragen benötigen einen freien RS485-Anschluss und HiveBus. Heizkreise, Raumfühler und Zähler hängen von Ausführung, Firmware und Hydraulik ab. Die Profile sind mit Testdaten geprüft. Die Freigabe am konkreten Regler bleibt Teil der Inbetriebnahme.

## Register und Grenzen

Alle Modbus-Adressen hier sind nullbasierte Protokolladressen. Die App verwendet nur FC03 und FC04. Die Nummer der Modbus-Einheit und den Port am Gerät prüfen.

### CTC EcoLogic M/L

Das eHive-Template `ctc-ecologic-pv` ist eine lokale Erweiterung. Die evcc-Temperatur kann etwa die obere Puffertemperatur darstellen. WärmeRadar liest die Messstellen der ersten Wärmepumpe direkt aus dem [CTC-BMS-Verzeichnis CR01143](https://ctc.se/file-download/8d8da8b1da79dae7a2f41a08c712f910.pdf).

- FC03, Temperaturen in Zehntelgrad. WP-Ausgang 62037, Eingang 62027, außen 62000, Raum 1 62203, Vorläufe 62011 bis 62014.
- 62015 ist der gemeinsame Rücklauf B7. Nur bei passender Hydraulik als Rücklauf von Heizkreis 1 aktivieren.
- 62017 liefert den Betriebszustand. Die Codes 3, 4, 5 und 33 dienen als Verdichterindikator, 4 für Abtauen, 33 für Warmwasser. 62168 liefert den Heizstabindikator.
- Eine eingetragene Frostschutzstufe aktiviert die Abfrage der Ladepumpe über 62107 (Zehntelprozent), sofern Bit 15 in 62537 gesetzt ist. Nur bei Status 0 oder 1 und passender Stufe vermutet WärmeRadar Frostschutz. Eine externe Frostschutzmeldung hat Vorrang. Status 3 steht für Heizen, 4 für Abtauen und 33 für Warmwasser. Kühlung erhält keinen Heizwert.
- Für die Wärmemenge ist kein hinreichend geprüfter Gesamtzähler hinterlegt. Bei vorhandener Wärmepumpe mit evcc-Zähler und Wärmeleser diese beiden Quellen beibehalten.

### Panasonic Aquarea

HeishaMon ist eine zusätzliche lokale HTTP-Anbindung. Die [HeishaMon-API](https://github.com/heishamon/HeishaMon/blob/main/README.md) und die [Themenliste](https://github.com/heishamon/HeishaMon/blob/main/MQTT-Topics.md) beschreiben die Werte. Die Verfügbarkeit hängt von der Baureihe und den freigegebenen Themen ab.

- Eine Anfrage an `/json` pro Messung. TOP6/5 für Vor-/Rücklauf, TOP14 außen, TOP33 Bedienteil, TOP36/37 Zonenvorläufe, TOP1 Durchfluss, TOP8 Verdichterfrequenz, TOP26 Abtauen, TOP20 Warmwasser und TOP60 interner Heizstab.
- Mit Zusatzdatenblock verwendet die App XTOP0 + XTOP2 für die elektrische und XTOP3 + XTOP5 für die thermische Leistung. Ohne diesen Block gelten TOP16 + TOP41 und TOP15 + TOP40. Die App verwendet nie beide Sätze zusammen.
- Heiz- und Warmwasserleistung werden über benachbarte Minutenmessungen integriert. Das Ergebnis ist eine Schätzung. Fehlende Kanäle bleiben offen, Kühlenergie wird nicht addiert. Bei Eigenverbrauch, Heizstab oder Abtauung kann der interne Messumfang von externen Zählern abweichen.

### Lambda und Zewotherm EU-L

[Modbus-Protokoll 2026, Kapitel 3](https://www.lambda-wp.com/fileadmin/userdaten/docs/downloads/regler/1_0_0_Modbusprotokoll_2026.pdf) und [evcc-Template](https://github.com/evcc-io/evcc/blob/a5efb09a2da4c5ccceeb31fa5e1a65d676d63890/templates/definition/charger/lambda-zewotherm.yaml). FC03, erste WP. 1012 in W, 1020 in Wh, 1011 in Zehntel-kW und 1022 in Wh. Beide Zähler als Int32 mit getauschten Wörtern ab Firmware 1.1.3. Prüfe vorab die Wortreihenfolge und den Messumfang am Display. Register 2 außen, 1004/1005 WP in Hundertstelgrad, 1006 l/h, 1010 Verdichterlast, 1003 Betriebsart, 1019 Zusatzheizung. HK1 ab 5002/5003 und Raum 5004. Weitere Heizkreise in 100er-Schritten.

### NIBE SMO S40

[NIBE Modbus S-Series, Seite 9](https://installer.nibe.eu/download/18.47aa975e18a8b43315f342c/1696946129027/Modbus%20S-Series.pdf#page=9) und [evcc-Template](https://github.com/evcc-io/evcc/blob/a5efb09a2da4c5ccceeb31fa5e1a65d676d63890/templates/definition/charger/nibe-s-series.yaml). FC04, Zehntelgrad. BT1/BT50 über 1/26, BT12/BT3 über 1478/1475, BT25/BT71 über 39/88. 1803 Verdichterfrequenz, 1805 Abtauen mit Wert 1 oder 2, 2196 Warmwasser. 2305 × 10 W und 3823 × 0,1 kWh stammen aus dem evcc-Template. Sie sind nicht für jede SMO-Version bestätigt. Bei fehlenden Registern oder abweichender Anzeige einen externen Stromzähler wählen.

### Stiebel Eltron WPMsystem

[ISG-Modbus-Handbuch, Kapitel 6](https://www.stiebel-eltron.de/toolbox/content/docs/anleitungen/installation/ISG_Modbus/321798-44755-9770_ISG%20Modbus_de_en_fr_it_nl_cs_sk_pl_hu.pdf). Die einbasierten Angaben wurden um eins reduziert. FC04. Temperaturen in Zehntelgrad über 512/515, 506, 583, 507 und 510. Betriebsstatus 2500 mit Bits 3, 5, 6 und 9. Wärme aus den kWh-/MWh-Paaren 3501/3502, 3504/3505, 3506/3507 und 3508/3509. Nicht verfügbare Teilzähler verhindern die Summe. Die Wärmesumme beinhaltet die Nachheizung, der Stromzähler sollte sie ebenfalls erfassen.

### iDM Navigator 2.0

[Registerliste Navigator 2.0](https://api.library.loxone.com/downloader/file/1480/iDM%20Mobus%20TCP%20Navigator%202.0%20DE.pdf) und [iDM-Unterlage für Lesezugriffe](https://www.idm-energie.at/wp-content/uploads/2021/04/tu_en_812584_myiDM_energy-Navigator-2.0.pdf). FC04 für Input-Register, Float32 mit getauschten Wörtern. Außen 1000, WP 1050/1052, HK A–G 1350 bis 1362 in Zweierschritten, Raum A 1364, Betriebsart 1090. Manche Integrationen verwenden FC03. Bei abweichender Firmware die Register einzeln unter zusätzlichen Sensoren prüfen.

## Aktueller evcc-Katalog

Die [deutsche evcc-Heizgeräteliste](https://docs.evcc.io/de/heating/) enthält am Prüftag 65 Einträge einschließlich Heizstäben. Die Konfigurationsbeispiele der 65 verlinkten Detailseiten nennen 36 unterschiedliche Templates. Der Vermerk „Zähler“ ist das Kennzeichen der evcc-Übersicht. Er garantiert weder einen fortlaufenden kWh-Zähler noch eine Wärmemenge, Vorlauf oder Abtauung. „Offen“ bezeichnet fehlende geprüfte Registerprofile in WärmeRadar. Ein in evcc vorhandener Stromzähler und separate Sensoren lassen sich auch dann manuell verwenden.

| evcc-Template | Modelle und jeweilige evcc-Doku | Zähler laut evcc | Gerätespezifische evcc-Parameter¹ | WärmeRadar |
|---|---|---|---|---|
| `MTec` | [M-Tec](https://docs.evcc.io/de/heating/m-tec/) | Ja | `tempsource` | Offen |
| `ac-elwa-2` | [my-PV AC ELWA 2](https://docs.evcc.io/de/heating/my-pv-ac-elwa-2/) | Ja | `scale`, `tempsource` | Heizstab |
| `ac-elwa-e` | [my-PV AC ELWA-E](https://docs.evcc.io/de/heating/my-pv-ac-elwa-e/) | Ja | `scale` | Heizstab |
| `ac-thor` | [my-PV AC•THOR](https://docs.evcc.io/de/heating/my-pv-ac-thor/) · [my-PV AC•THOR 9s](https://docs.evcc.io/de/heating/my-pv-ac-thor-9s/) | Ja | `tempsource`, `scale` | Heizstab |
| `askoheat` | [Askoma ASKOHEAT+](https://docs.evcc.io/de/heating/askoma-askoheatplus/) | Ja | `tempsensor` | Heizstab |
| `daikin-altherma` | [Daikin HomeHub air2air (SG Ready)](https://docs.evcc.io/de/heating/daikin-homehub-air2air-sg-ready/) | – | – | Offen |
| `daikin-homehub` | [Daikin Altherma 4 (SG Ready)](https://docs.evcc.io/de/heating/daikin-altherma-4-sg-ready/) · [Daikin HomeHub (SG Ready)](https://docs.evcc.io/de/heating/daikin-homehub-sg-ready/) | – | `tempsource` | Offen |
| `eebus-ohpcf-bosch` | [Bosch Compress 3800i AW (EEBus)](https://docs.evcc.io/de/heating/bosch-compress-3800i-aw-eebus/) · [Bosch Compress 5800i AW (EEBus)](https://docs.evcc.io/de/heating/bosch-compress-5800i-aw-eebus/) · [Bosch Compress 6800i AW (EEBus)](https://docs.evcc.io/de/heating/bosch-compress-6800i-aw-eebus/) · [Bosch Compress 8800i AW (EEBus)](https://docs.evcc.io/de/heating/bosch-compress-8800i-aw-eebus/) · [Buderus Kaskade WLW MBE+ mit Logamatic WPM400 K (EEBus)](https://docs.evcc.io/de/heating/buderus-kaskade-wlw-mbeplus-mit-logamatic-wpm400-k-eebus/) · [Buderus Logatherm WLW166i MBB AR (EEBus)](https://docs.evcc.io/de/heating/buderus-logatherm-wlw166i-mbb-ar-eebus/) · [Buderus Logatherm WLW176i MB AR (EEBus)](https://docs.evcc.io/de/heating/buderus-logatherm-wlw176i-mb-ar-eebus/) · [Buderus Logatherm WLW186i MB AR (EEBus)](https://docs.evcc.io/de/heating/buderus-logatherm-wlw186i-mb-ar-eebus/) · [Buderus Logatherm WLW186i MBE+ AR (EEBus)](https://docs.evcc.io/de/heating/buderus-logatherm-wlw186i-mbeplus-ar-eebus/) | Ja | `ski`, `ip`, `reboost`, `disablepowerlimiter` | Offen |
| `eebus-ohpcf-wolfvaillant` | [Vaillant aroTHERM plus (EEBus)](https://docs.evcc.io/de/heating/vaillant-arotherm-plus-eebus/) · [Vaillant EEBus](https://docs.evcc.io/de/heating/vaillant-eebus/) · [Wolf CHA-Monoblock (07, 10, 16/20, 20/24 with EEBus)](https://docs.evcc.io/de/heating/wolf-cha-monoblock-07-10-16-20-20-24-with-eebus/) · [Wolf EEBus](https://docs.evcc.io/de/heating/wolf-eebus/) · [Wolf FHA-Monoblock (EEBus)](https://docs.evcc.io/de/heating/wolf-fha-monoblock-eebus/) | Ja | `ski`, `ip`, `reboost`, `disablepowerlimiter` | Offen |
| `ego-smartheater` | [E.G.O. Smart Heater](https://docs.evcc.io/de/heating/e-g-o-smart-heater/) | – | – | Heizstab |
| `emsesp` | [Bosch SG Ready](https://docs.evcc.io/de/heating/bosch-sg-ready/) · [Buderus SG Ready](https://docs.evcc.io/de/heating/buderus-sg-ready/) · [Junkers SG Ready](https://docs.evcc.io/de/heating/junkers-sg-ready/) | Ja | `token`, `powersource`, `tempsource`, `sg1`, `sg4`, `powercontrol`, `value_normal_sg4`, `value_normal_sg1`, `value_boost_sg4`, `value_boost_sg1`, `value_dim_sg1`, `value_dim_sg4`, `cache` | Offen |
| `glen-dimplex` | [Glen Dimplex WPM (SG Ready)](https://docs.evcc.io/de/heating/glen-dimplex-wpm-sg-ready/) | – | – | Offen |
| `idm` | [IDM](https://docs.evcc.io/de/heating/idm/) | Ja | `tempsource` | Navigator 2.0 |
| `kermi` | [Bösch x-change](https://docs.evcc.io/de/heating/bosch-x-change/) · [Kermi x-center pro](https://docs.evcc.io/de/heating/kermi-x-center-pro/) | Ja | `tempsource`, `watchdog` | Offen |
| `lambda-zewotherm` | [Lambda EU-L Serie](https://docs.evcc.io/de/heating/lambda-eu-l-series/) · [Zewotherm EU-L Serie](https://docs.evcc.io/de/heating/zewotherm-eu-l-series/) | Ja | `tempsource`, `firmware`, `excess`, `watchdog` | EU-L ab 1.1.3 |
| `lg-therma` | [LG Therma V R290 Monobloc (SG Ready)](https://docs.evcc.io/de/heating/lg-therma-v-r290-monobloc-sg-ready/) | – | `device`, `baudrate`, `comset`, `tempsource`, `energystate`, `haspower` | Offen |
| `lg-thinq` | [LG Warmwasser-Wärmepumpe (ThinQ)](https://docs.evcc.io/de/heating/lg-heat-pump-water-heater-thinq/) | – | `token`, `country`, `device`, `normal`, `setpoint`, `cache` | Offen |
| `luxtronik` | [alpha innotec](https://docs.evcc.io/de/heating/alpha-innotec/) · [Buderus Logamatic HMC 20](https://docs.evcc.io/de/heating/buderus-logamatic-hmc-20/) · [Buderus Logamatic HMC 20 Z](https://docs.evcc.io/de/heating/buderus-logamatic-hmc-20-z/) · [CTA All-In-One Aeroplus](https://docs.evcc.io/de/heating/cta-all-in-one-aeroplus/) · [Elco](https://docs.evcc.io/de/heating/elco/) · [Nibe AP-AW10](https://docs.evcc.io/de/heating/nibe-ap-aw10/) · [Novelan WPR NET](https://docs.evcc.io/de/heating/novelan-wpr-net/) · [Roth ThermoAura](https://docs.evcc.io/de/heating/roth-thermoaura/) · [Roth ThermoTerra](https://docs.evcc.io/de/heating/roth-thermoterra/) · [Wolf BWL](https://docs.evcc.io/de/heating/wolf-bwl/) · [Wolf BWS](https://docs.evcc.io/de/heating/wolf-bws/) | – | `heatoffset`, `wwoffset` | Offen |
| `mypv-hea-35` | [my-PV HEA•THOR IoT 3.5 kW](https://docs.evcc.io/de/heating/my-pv-hea-thor-iot-3-5-kw/) | Ja | `tempsource` | Heizstab |
| `mypv-hea-90` | [my-PV HEA•THOR IoT 9.0 kW](https://docs.evcc.io/de/heating/my-pv-hea-thor-iot-9-0-kw/) | Ja | `tempsource` | Heizstab |
| `nibe-s-series` | [NIBE Nibe S-Series (SG Ready)](https://docs.evcc.io/de/heating/nibe-nibe-s-series-sg-ready/) | – | `tempsource`, `powercontrol` | SMO S40 + S2125/F2120 |
| `ochsner-bwwp` | [Ochsner BWWP Genius 333](https://docs.evcc.io/de/heating/ochsner-bwwp-genius-333/) | – | – | Offen |
| `onekey` | [1SINQ OneKey](https://docs.evcc.io/de/heating/1sinq-onekey/) | Ja | `topic` | Offen |
| `ovum-mira` | [OVUM MIRA](https://docs.evcc.io/de/heating/ovum-mira/) | Ja | `tempsource`, `wpmid` | Offen |
| `solvis` | [Solvis SolvisControl 2/3](https://docs.evcc.io/de/heating/solvis-solviscontrol-2-3/) | Ja | `tempsource`, `tempnormal`, `tempboost` | Offen |
| `stiebel-lwa` | [Stiebel Eltron LWA/LWZ (SG Ready)](https://docs.evcc.io/de/heating/stiebel-eltron-lwa-lwz-sg-ready/) · [Tecalor THZ (SG Ready)](https://docs.evcc.io/de/heating/tecalor-thz-sg-ready/) | – | `tempsource` | Offen |
| `stiebel-wpm` | [Stiebel Eltron WPM 3/3i (SG Ready)](https://docs.evcc.io/de/heating/stiebel-eltron-wpm-3-3i-sg-ready/) | – | `tempsource` | Offen |
| `stiebel-wpmsystem` | [Stiebel Eltron WPMsystem (SG Ready)](https://docs.evcc.io/de/heating/stiebel-eltron-wpmsystem-sg-ready/) | Ja | `tempsource` | ISG WPMsystem |
| `vaillant` | [Vaillant SensoNET (API)](https://docs.evcc.io/de/heating/vaillant-sensonet-api/) | – | `realm`, `zone`, `setpoint`, `system`, `reboost`, `hysteresis` | Offen |
| `vaillant-bulex` | [Bulex MiGo Link (API)](https://docs.evcc.io/de/heating/bulex-migo-link-api/) | – | `zone`, `setpoint`, `system` | Offen |
| `vaillant-demirdokum` | [DemirDöküm MyDemirDokum (API)](https://docs.evcc.io/de/heating/demirdokum-mydemirdokum-api/) | – | `zone`, `setpoint`, `system` | Offen |
| `vaillant-glow-worm` | [Glow-worm MiGo Link (API)](https://docs.evcc.io/de/heating/glow-worm-migo-link-api/) | – | `zone`, `setpoint`, `system` | Offen |
| `vaillant-saunier-duval` | [Saunier Duval MiGo Link (API)](https://docs.evcc.io/de/heating/saunier-duval-migo-link-api/) | – | `realm`, `zone`, `setpoint`, `system` | Offen |
| `viessmann` | [Viessmann Heatpump (API)](https://docs.evcc.io/de/heating/viessmann-heatpump-api/) | – | `clientid`, `redirecturi`, `gateway_serial`, `installation_id`, `device_id`, `measurements` | Offen |
| `weishaupt` | [Weishaupt AEROBLOCK/BIBLOCK/SPLITBLOCK/GEOBLOCK](https://docs.evcc.io/de/heating/weishaupt-aeroblock-biblock-splitblock-geoblock/) | – | `tempsource` | Offen |
| `xtherma` | [Xtherma](https://docs.evcc.io/de/heating/xtherma/) | – | – | Offen |

¹ Auswahl der Konfigurationsschlüssel aus den YAML-Beispielen. Allgemeine Angaben wie Adresse, Port, Zugangsdaten, Unit-ID, Timeout und Leistungsbegrenzung sind weggelassen. Die Spalte beschreibt die Einrichtung in evcc. Für die konkreten WärmeRadar-Messwerte gelten die sechs Profile oben.
