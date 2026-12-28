# Monitor-Temp-Water

> Dieses Projekt wurde mit Unterstützung von Claude (Anthropic) angefertigt.

Raumtemperaturgeführte Heizungsregelung mit ESPHome und Home Assistant. Ein Wemos D1 mini (Gerätename `monitor-tw`) misst Zulauf, Vorlauf und Rücklauf und stellt alle 15 Sekunden den Mischer so, dass der Führungsraum (Wohnzimmer) seine Solltemperatur erreicht. Nebenbei überwacht er den Überlaufeimer des Ausgleichsbehälters.

Der Mischer wird nicht direkt geschaltet, sondern über ein Cover in Home Assistant (`cover.rollaktor1`). **Ohne Home Assistant regelt das Gerät nicht**, der Mischer bleibt dann in seiner letzten Stellung stehen.

## Dateien

| Datei | Inhalt |
|---|---|
| `Monitor-TW.yaml` | **aktuelle Konfiguration** |
| `Heizung.fzz` | Lochrasterplatine (Fritzing) |
| `US-Sensor-Traeger*` | Halter für den Ultraschallsensor (FreeCAD, STL, G-Code) |
| `Heizungsregelung-monitor-tw-Regelungslogik.pdf` | Regelungslogik, Stand 29.10.2026, **teilweise überholt** (maßgeblich ist die YAML) |
| `Monitor-TW-old20261023.yaml` | alte Fassung vor der Raumregelung |
| `Blink.yaml`, `Test-DS.yaml`, `test1.yaml`, `testultra.yml` | Testprogramme |

## Hardware

| D1 mini | GPIO | Funktion |
|---|---|---|
| D2 | GPIO4 | 1-Wire-Bus mit vier Dallas-Fühlern |
| D1 | GPIO5 | Ultraschall Trigger (RCW-0001) |
| D5 | GPIO14 | Ultraschall Echo |
| D4 | GPIO2 | eingebaute LED |
| D6, D7 | GPIO12, GPIO13 | Relais Auf/Zu, vorgesehen, nicht genutzt |

Die Fühler werden bewusst über ihren Index angesprochen: 0 Rücklauf, 1 Heizungskeller, 2 Zulauf, 3 Vorlauf. Werden beim Start nicht genau vier gefunden oder liefert einer keinen Wert, sperrt die Regelung und `HZG_Sensorfehler` meldet ein Problem. Nach einem Fühlertausch die Zuordnung prüfen, die Reihenfolge kann sich ändern.

## Regelung

Zwei ineinander geschachtelte Kreise:

1. **Heizkurve:** Außentemperatur (60-min-Mittel), Neigung und Offset ergeben den Grund-Sollvorlauf.
2. **Äußerer Kreis (Raum):** korrigiert ihn um 3 K je Kelvin Raumfehler plus einen gelernten Wert, zusammen höchstens ±15 K. Gelernt wird je Außentemperatur an den Stützstellen −10 bis +15 °C.
3. **Innerer Kreis (Mischer):** vergleicht den Sollvorlauf mit dem vorausberechneten Vorlauf und verschiebt den Mischer um höchstens 2 % je Zyklus. Totband ±1 K, Mindestschritt 2 %.

Vor jedem Anstieg im Zeitplan wird vorgeheizt. Die nötige Zeit je Kelvin lernt die Regelung selbst. Beim **Boost** fährt der Mischer dabei ganz auf, bis der Raum 0,3 K unter dem Ziel liegt. Boost greift im Heizbetrieb auch, wenn der Raum mindestens 1,5 K zu kalt ist, z. B. nach einem Urlaub.

### Betriebsmodi (`HZG_Betriebsmodus`)

| Modus | Verhalten |
|---|---|
| Regelbetrieb | Raum-Soll nach Zeitplan |
| Partybetrieb | Raum-Soll nur aus `HZG_Wunschtemp`, kein Zeitplan |
| Powerbetrieb | Mischer ganz auf, endet nach `HZG_Power_Dauer` |
| Manuell | Mischer von Hand über das Cover, endet nach `HZG_Manuell_Dauer` |
| Kennlinie | reine Heizkurve ohne Raumregelung |
| Vorlaufbetrieb | `HZG_Wunschtemp` ist der Sollvorlauf |

Powerbetrieb und Manuell fallen nach einem Neustart auf Regelbetrieb zurück, die übrigen Modi bleiben erhalten. Eine Handänderung von `HZG_Wunschtemp` gilt im Regelbetrieb bis zum nächsten Schaltpunkt.

### Zeitplan

Zwei Listen in Home Assistant, gleich viele Einträge (höchstens 10), getrennt mit Semikolon:

```
input_text.hzg_zeiten:        SA;SU+30;23:00
input_text.hzg_temperaturen:  21;21,5;19
```

- Zeiten als `HH:MM` oder relativ zu Sonnenaufgang (`SA`) und Sonnenuntergang (`SU`), Versatz bis ±240 Minuten
- Temperaturen von 12 bis 23 °C
- Änderungen gelten erst, wenn beide Listen 2 Minuten unverändert sind.
- Der Abschnitt mit der niedrigsten Temperatur gilt als Absenkung.
- Ist eine Liste ungültig, schaltet das Gerät auf Partybetrieb mit 21 °C (nicht in den Modi Kennlinie und Vorlaufbetrieb). Zurück geht es nur von Hand.

### Prioritäten

Die erste zutreffende Bedingung gewinnt. Die Nummer steht im Sensor `Mischer Letzte Priorität` und im Log.

| Prio | Bedingung | Mischer |
|---|---|---|
| 100 | Start läuft noch | – |
| 99 | Manuell | von Hand, nur Vorlauf-Max greift noch ein |
| 97 | Fühlerfehler | bleibt stehen |
| 94 / 92 | Außentemperatur / Heizkurve fehlt | bleibt stehen |
| 85 | Powerbetrieb oder Boost | ganz auf, 60 und 50 bleiben wirksam |
| 70 | Heizgrenze erreicht (1 K Hysterese) | zu |
| 80 | alle Heizkörperventile zu | Startposition |
| 60 | Vorlauf-Max erreicht | zu |
| 50 | Zulauf unter Kessel-Mindesttemperatur | bleibt stehen |
| 65 | Sollvorlauf 2 K unter dem Rücklauf und Raum nicht zu kalt | zu |
| 66 | Anfahren nach 65, 70 oder 85 | fährt auf Startposition |
| 55 | Zulauf weniger als 5 K über Rücklauf | bleibt stehen |
| 0 | Totband oder unter Mindestschritt | bleibt stehen |
| +1 / −1 | Regeln | auf / zu |

Im Vorlaufbetrieb gelten 70 und 65 nicht.

## Benötigte Entitäten in Home Assistant

| Entität | Zweck |
|---|---|
| `cover.rollaktor1` | Mischer, Cover mit Position |
| `sensor.egwz_temp_mittel` | Raumtemperatur des Führungsraums |
| `sensor.tempext` | Außentemperatur |
| `binary_sensor.heizung_mindestens_ein_ventil_offen` | mindestens ein Heizkörperventil offen |
| `binary_sensor.heizung_wz_mindestens_ein_fenster_offen` | Fenster offen, sperrt das Lernen |
| `input_text.hzg_zeiten`, `input_text.hzg_temperaturen` | Zeitplan |
| `input_text.hzg_lerntabelle` | Sicherung der Lernwerte |
| `weather.openweathermap` | Bewölkung und Wind, nur fürs Log |

Mischer und Raumsensor lassen sich oben in der YAML tauschen (`mischer_entity`, `raumtemp_quelle`).

In der ESPHome-Integration muss für das Gerät erlaubt sein, **Aktionen in Home Assistant auszuführen**. Sonst fährt der Mischer nicht.

## Installation

1. `secrets.yaml` anlegen, sie wird nicht eingecheckt. Benötigt werden die WLAN-Einträge wie in `secrets.example.yaml` aus [HolliDolli/Vorlage](https://github.com/HolliDolli/Vorlage), zusätzlich `hzg_breitengrad` und `hzg_laengengrad` für die Sonnenzeiten.
2. Die Entitäten aus der Tabelle oben in Home Assistant bereitstellen.
3. Flashen: `esphome run Monitor-TW.yaml` (das erste Mal per USB, danach per OTA)

## Beim Ändern beachten

- **Neue Werte mit `restore_value` nur ans Ende anfügen**, bestehende nie umsortieren oder entfernen. Der ESP8266 legt sie der Reihe nach im Flash ab, sonst fallen alle folgenden Einstellungen auf ihren Standardwert zurück.
- **Reihenfolge der Betriebsmodi nicht ändern**, der Code arbeitet mit dem Index.
- **Lernwerte** liegen in Home Assistant statt im Flash, um Schreibzyklen zu sparen. Sie werden nur beim Start gelesen und höchstens alle 30 Minuten gesichert. Nach einer Handänderung der Lerntabelle das Gerät sofort neu starten, sonst wird sie überschrieben.
- `PID Ki` und `PID Kd` sind ohne Funktion und bleiben nur wegen der vorhandenen Entitäten.

## Datenlog

In jedem Zyklus sendet das Gerät das Event `esphome.heizung_messung` mit Messwerten, Sollwerten, Priorität und Einstellungen. Eine Automation in Home Assistant schreibt daraus eine CSV-Datei. Neue Felder immer hinten anhängen.

## Überlaufeimer

Der Ultraschallsensor misst jede Minute den Abstand zur Wasseroberfläche. `HZG_Eimer_Abstand_geschaetzt` glättet ihn über rund 30 Minuten und rechnet bei Sensorausfall mit `HZG_Eimer_Fuellrate` weiter. Kommt 20 Minuten lang keine gültige Messung, meldet `HZG_Eimer_Sensorproblem` eine Störung.
