# 🔧 Umsetzung

Wie das System aufgebaut ist, wie es sich verhält und in welchen Phasen es
entstanden ist. Pinbelegung, Code und Bauanleitung stehen bewusst nur im
Repository, damit es keine zwei unterschiedlichen Stände gibt:

| Thema | Wo |
|---|---|
| Pinbelegung und Hardware-Fakten | [CLAUDE.md](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/CLAUDE.md#angeschlossene-bauteile--pin-belegung) |
| Hauptfirmware | [alarm_system.ino](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Code/alarm_system/alarm_system.ino) |
| Schaltplan | [SCHALTPLAN.png](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Schaltplan/SCHALTPLAN.png) |
| Gehäuse: Planung, Druck, Zusammenbau | [gehaeuse.md](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/gehaeuse.md) |
| Bedienungsanleitung | [anleitung.md](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/anleitung.md) · [PDF](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Anleitung/Mini%20Security%20System%20Manual.pdf) |

## Systemüberblick

Der Arduino Uno liest drei Eingaben, entscheidet im Zustandsautomaten und
steuert zwei Ausgaben. Erlaubte RFID-Karten liegen im internen EEPROM und
überstehen so auch ein neues Hochladen des Sketches.

```mermaid
flowchart LR
    subgraph IN["Eingaben"]
        K["⌨️ Keypad 4x4"]
        R["📶 RFID-Leser RC522"]
        P["👁️ Bewegungsmelder HC-SR501"]
    end
    U(["🧠 Arduino Uno R3<br/>Zustandsautomat"])
    E[("💾 EEPROM<br/>gespeicherte Karten")]
    subgraph OUT["Ausgaben"]
        O["🖥️ OLED 1,3 Zoll"]
        B["🔊 Passiver Buzzer"]
    end
    K -- "Matrix-Scan" --> U
    R -- "SPI" --> U
    P -- "digital" --> U
    U -- "I²C" --> O
    U -- "tone()" --> B
    U <--> E
```

## Zustandsautomat

```mermaid
stateDiagram-v2
    [*] --> Unscharf
    Unscharf --> Ausgangsverzögerung: PIN oder Karte
    Ausgangsverzögerung --> Scharf: nach 10 s
    Ausgangsverzögerung --> Unscharf: PIN oder Karte
    Scharf --> Alarm: Bewegung
    Scharf --> Unscharf: PIN oder Karte
    Alarm --> Unscharf: PIN oder Karte
    Alarm --> Scharf: nach 30 s
    Unscharf --> Admin: A + Admin-PIN
    Admin --> Unscharf: * oder 20 s Leerlauf

    Unscharf: ❤️ Unscharf
    Ausgangsverzögerung: 💀 Ausgangsverzögerung (Piepen)
    Scharf: 💀 Scharf
    Alarm: 💀 ALARM (Sirene, Display blinkt)
    Admin: 📋 Admin-Menü
```

Außerhalb des Alarms gilt: **3 falsche Eingaben** (PIN, Admin-PIN oder
unbekannte Karte) lösen sofort den Alarm aus. Während der Alarm läuft, werden
falsche Eingaben ignoriert. Nur die richtige PIN oder eine bekannte Karte
beendet ihn.

### Bedienung in Kürze

| Taste | Wirkung |
|---|---|
| <kbd>0</kbd> … <kbd>9</kbd> | PIN eingeben (Anzeige nur als `*`) |
| <kbd>#</kbd> | Eingabe bestätigen |
| <kbd>*</kbd> | Eingabe löschen · im Admin-Menü: zurück |
| <kbd>A</kbd> | im Zustand UNSCHARF: Admin-Menü (danach Admin-PIN + <kbd>#</kbd>) |
| <kbd>B</kbd> | im Zustand UNSCHARF: RFID-Leser neu starten |
| 💳 Karte | wirkt wie die richtige PIN, wenn sie gespeichert ist |

## Projektphasen

### 1 · Hardware-Aufbau und Bring-up

Alle Bauteile wurden auf dem Breadboard verdrahtet und mit
[`hardware_test`](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Code/hardware_test/hardware_test.ino)
einzeln geprüft: OLED, Keypad, Buzzer und Bewegungsmelder. Dabei hat sich
herausgestellt, dass das Display einen **SH1106**-Controller hat und nicht den
weit verbreiteten SSD1306.

> [!NOTE]
> ✏️ **TODO (Team):** Foto vom Breadboard-Aufbau einfügen und 1–2 Sätze dazu,
> wie der Aufbau gelaufen ist (z. B. was zuerst nicht funktioniert hat).

### 2 · Firmware-Grundfunktion

In einem Schritt entstand der komplette Zustandsautomat: PIN mit `*`-Maske,
Herz und Totenkopf, nicht blockierende Töne und eine 30-Sekunden-Sirene. Die
Ausgangsverzögerung von 10 Sekunden kam als Vorschlag von Claude Code dazu.
→ [Entwicklungsverlauf, Prompt 1](Entwicklungsverlauf#-prompt-1--auftrag-komplette-firmware)

### 3 · Kampf um den Arbeitsspeicher

Der Uno hat nur 2048 Byte SRAM, das Display braucht davon allein 1024. Die
Folgen waren erst Pixelmüll auf dem Display, dann zufällige Neustarts und
falsch erkannte PINs. Gelöst wurde das, indem alle Texte mit `F()` in den Flash
wandern und der Keypad-Scan selbst geschrieben ist (die Library kostete rund
120 Byte).
→ [Prompt 2](Entwicklungsverlauf#-prompt-2--display-zeigt-pixelmüll) ·
[Prompt 4](Entwicklungsverlauf#-prompt-4--neustarts-beim-scharfschalten-text-soll-weg)

### 4 · RFID und Rechtevergabe

Der RC522 wurde als zweiter Weg zum Scharf- und Unscharfschalten ergänzt. Weil
er den SPI-Bus braucht, ist der Bewegungsmelder auf einen anderen Pin
umgezogen. Auf Anregung der Lehrkraft kamen dazu:
- ein **Admin-Menü**, in dem Karten direkt am Gerät angelernt und gelöscht
  werden (gespeichert im EEPROM)
- ein **RFID-Reset** auf Taste <kbd>B</kbd>, falls der Leser hängt

→ [Prompt 5](Entwicklungsverlauf#-prompt-5--kollisionserkennung-und-rechtevergabe-bei-rfid) ·
[Prompt 6](Entwicklungsverlauf#-prompt-6--rechtevergabe-umsetzen-karten-außerhalb-des-codes-verwalten) ·
[Prompt 7](Entwicklungsverlauf#-prompt-7--rfid-reset)

### 5 · Gehäuse

Zwei Gehäuse, verbunden über ein 3-adriges Kabel: das **Bedienteil** außen
neben der Tür und das **Sensorteil** innen im Raum. Der Bewegungsmelder sieht
nicht durch die Wand. Wer am Keypad steht, löst also nichts aus, erst wer den
Raum betritt. Ein 60°-Keil dreht den Sensor zur Tür, damit er den ganzen
Eingang abdeckt.

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/Gehaeuse/bilder/zusammengebaut.png" alt="Bedienteil und Sensorteil zusammengebaut"><br><sub>Bedienteil und Sensorteil auf dem Keil</sub></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/Gehaeuse/bilder/montage.svg" alt="Montage von oben: Erfassungsbereich des Sensors deckt den Eingang ab"><br><sub>Montage von oben: Erfassungsbereich</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/Gehaeuse/bilder/explosion.png" alt="Explosionszeichnung des Bedienteils"><br><sub>Explosionszeichnung</sub></td>
    <td align="center"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/Gehaeuse/bilder/druckplatte.png" alt="Alle Druckteile auf dem Druckbett"><br><sub>Alle fünf Teile auf dem Druckbett</sub></td>
  </tr>
</table>

→ [Prompt 10](Entwicklungsverlauf#-prompt-10--gehäuse-für-den-3d-druck) ·
[Prompt 11](Entwicklungsverlauf#-prompt-11--sensor-schräg-zur-tür) ·
[Prompt 12](Entwicklungsverlauf#-prompt-12--sensor-noch-stärker-zur-tür) ·
[Gehäuse-Anleitung](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/gehaeuse.md)

> [!NOTE]
> ✏️ **TODO (Team):** Sobald gedruckt: Fotos vom echten Gehäuse ergänzen. Was
> hat beim Druck oder Zusammenbau nicht gepasst?

### 6 · Präsentation im Repository

Damit das Projekt auch ohne Gerät verständlich ist, gibt es animierte Grafiken
in der README und ein **interaktives 3D-Modell** im Browser. Darin läuft die
gleiche Logik wie in der Firmware, wahlweise als loser Aufbau oder im Gehäuse.

<p align="center">
  <a href="https://bbz-aifs51.github.io/LF7-Projekt_GAS/#enclosure"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/docs/social-preview.png" alt="3D-Modell im Browser öffnen" width="70%"></a><br>
  <sub>Bild anklicken, um das 3D-Modell zu öffnen</sub>
</p>

→ [Prompt 8](Entwicklungsverlauf#-prompt-8--3d-animationen-und-neue-readme) ·
[Prompt 13](Entwicklungsverlauf#-prompt-13--vorschaubilder-gehäuse-im-3d-modell-social-preview) ·
[Prompt 15](Entwicklungsverlauf#-prompt-15--holo-look-für-banner-und-social-preview)

### 7 · Feinschliff

Beim Testen fiel auf, dass eine falsche Eingabe während des Alarms die Sirene
abbrach. Jetzt wird eine falsche Eingabe im Alarm ignoriert.
→ [Prompt 16](Entwicklungsverlauf#-prompt-16--falsche-eingabe-bricht-den-alarm-ab)

## Probleme und Lösungen

| Symptom | Ursache | Lösung |
|---|---|---|
| Display bleibt leer oder zeigt Streifen | Das Display hat einen SH1106-Controller, kein SSD1306 | Library *Adafruit SH110X*, Klasse `Adafruit_SH1106G` |
| Pixelmüll auf dem Display | Der Stack läuft in den Display-Puffer (zu wenig SRAM) | Texte mit `F()` in den Flash, kein `snprintf` |
| Neustarts, richtige PIN wird als falsch erkannt | Nur noch 205 Byte SRAM frei, die Keypad-Library braucht ~120 Byte | Keypad-Matrix selbst scannen, Tastenbelegung im Flash |
| Buzzer-Pin bleibt nach dem Start auf HIGH | `SPI.begin()` schaltet D10 (SS-Pin) auf HIGH, dort hängt der Buzzer | Buzzer-Pin erst **nach** `SPI.begin()` einrichten |
| Bewegungsmelder und RFID brauchen denselben Pin | D11 ist fest die SPI-Leitung MOSI | Bewegungsmelder auf A2 umgezogen |
| Keypad träge, Sirene stockt | Eine Abfrage des RC522 blockiert ~25 ms, wenn keine Karte da ist | Kartenleser nur alle 200 ms abfragen |
| Falsche Eingabe beendet den Alarm | Der Fehlerton hat die Sirene ersetzt | Im Alarm werden falsche Eingaben ignoriert |

## Stand und offene Punkte

> [!NOTE]
> ✏️ **TODO (Team):** Liste aktuell halten.

- [x] Alle Muss-Anforderungen umgesetzt, siehe [Projektauftrag](Projektauftrag#anforderungen)
- [ ] Bugfix aus Prompt 16 am echten Aufbau getestet
- [ ] Freier SRAM nach dem Entfernen der Keypad-Library gemessen: ✏️ TODO Byte (erwartet ~320)
- [ ] RFID-Reset (<kbd>B</kbd>) mit absichtlich getrenntem Leser getestet
- [ ] Gehäusemaße am echten Aufbau nachgemessen
- [ ] Gehäuse gedruckt und montiert
