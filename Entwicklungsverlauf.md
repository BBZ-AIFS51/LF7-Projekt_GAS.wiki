# 🧭 Entwicklungsverlauf

Die Firmware, das 3D-Modell, das Gehäuse und diese Doku sind im Dialog mit dem
KI-Assistenten **Claude Code** entstanden. Jeder Prompt und jede Antwort ist im
Repository protokolliert. Diese Seite zeigt den Verlauf als Zeitleiste: pro
Prompt, worum es ging und was dabei herauskam.

> [!TIP]
> Das vollständige Protokoll mit allen Antworten im Wortlaut steht in
> [MDs/entwicklungsverlauf.md](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md).
> Unter jeder Karte führt ein Link direkt zum passenden Eintrag.

| **17** | **6** | **3** | **2** |
|:---:|:---:|:---:|:---:|
| Prompts | Sitzungen | Fehler gefunden und behoben | Anregungen der Lehrkraft umgesetzt |

## Überblick

### Zeitleiste

```mermaid
timeline
    title Projekt GAS – Prompts nach Sitzung
    section Firmware
        ab 08.09. : P1 Komplette Firmware
                  : P2 Display zeigt Pixelmüll
                  : P3 Dokumentation
                  : P4 Neustarts und Speicher
                  : P5 RFID-Begriffe erklärt
                  : P6 Admin-Menü für Karten
        22.09. : P7 RFID-Reset
    section Darstellung und Gehäuse
        23.09. : P8 README und 3D-Modell
               : P9 Alles auf Englisch
               : P10 Gehäuse-Entwurf
        29.09. : P11 Sensor-Keil 30 Grad
               : P12 Sensor-Keil 60 Grad
        30.09. : P13 Gehäuse im 3D-Modell
               : P14 Banner mit Gehäuse
               : P15 Holo-Look
    section Feinschliff
        06.10. : P16 Bugfix Alarm
               : P17 Projekt-Wiki
```

### Wie die Prompts aufeinander aufbauen

Kaum ein Prompt steht für sich. Meist hat ein Ergebnis die nächste Frage
ausgelöst: ein Fehler beim Testen, eine Anregung der Lehrkraft oder eine neue
Idee.

```mermaid
flowchart LR
    P1["💻 P1<br/>Firmware"]
    P2["🐞 P2<br/>Pixelmüll"]
    P3["📝 P3<br/>Protokoll"]
    P4["🐞 P4<br/>Neustarts"]
    P5["💡 P5<br/>RFID-Begriffe"]
    P6["💻 P6<br/>Admin-Menü"]
    P7["💻 P7<br/>RFID-Reset"]
    P8["🎨 P8<br/>README + 3D"]
    P9["🎨 P9<br/>Englisch"]
    P10["📦 P10<br/>Gehäuse"]
    P11["📦 P11<br/>Keil 30°"]
    P12["📦 P12<br/>Keil 60°"]
    P13["🎨 P13<br/>Gehäuse im 3D"]
    P14["🎨 P14<br/>Banner"]
    P15["🎨 P15<br/>Holo-Look"]
    P16["🐞 P16<br/>Bugfix Alarm"]
    P17["📝 P17<br/>Wiki"]

    P1 -- "Test am Gerät" --> P2 -- "zu wenig SRAM" --> P4
    P1 -. "Lehrkraft" .-> P5 --> P6
    P6 -. "Lehrkraft" .-> P7
    P1 -- "Test am Gerät" --> P16
    P8 --> P9
    P8 --> P13
    P10 --> P11 --> P12 --> P13
    P13 --> P14 --> P15
    P3 --> P17

    classDef fw fill:#d0e7ff,stroke:#0969da,color:#0a3069
    classDef bug fill:#ffd8d3,stroke:#cf222e,color:#82071e
    classDef info fill:#fff1c2,stroke:#9a6700,color:#4d2d00
    classDef vis fill:#ead9ff,stroke:#8250df,color:#3e1f79
    classDef box fill:#d2f4dc,stroke:#1a7f37,color:#044f1e
    classDef doc fill:#e6e9ed,stroke:#59636e,color:#1f2328
    class P1,P6,P7 fw
    class P2,P4,P16 bug
    class P5 info
    class P8,P9,P13,P14,P15 vis
    class P10,P11,P12 box
    class P3,P17 doc
```

<sub>Durchgezogene Pfeile: Ergebnis führt direkt zum nächsten Prompt · gestrichelt: Anregung der Lehrkraft</sub>

### Themenbereiche

<table>
<tr>
<td width="55%">

| | Bereich | Prompts |
|:---:|---|---|
| 💻 | Firmware-Funktionen | 1, 6, 7 |
| 🐞 | Fehlerbehebung | 2, 4, 16 |
| 💡 | Erklärung / Wissen | 5 |
| 🎨 | Darstellung (README, 3D-Modell, Grafiken) | 8, 9, 13, 14, 15 |
| 📦 | Gehäuse | 10, 11, 12 |
| 📝 | Dokumentation | 3, 17 |

</td>
<td width="45%">

```mermaid
pie
    "Firmware" : 3
    "Fehlerbehebung" : 3
    "Erklärung" : 1
    "Darstellung" : 5
    "Gehäuse" : 3
    "Dokumentation" : 2
```

</td>
</tr>
</table>

---

## 📆 Ab 08.09.2026 · Die Firmware entsteht

<sub>Die Prompts 1–6 sind im Protokoll nicht einzeln datiert. Sie liegen zwischen der ersten Sitzung am 08.09. und dem 22.09.</sub>

### 💻 Prompt 1 — Auftrag: komplette Firmware

**Wir wollten:** die komplette Firmware für unser Mini-Sicherheitssystem, mit PIN, Totenkopf und Herz, Tönen und 30-Sekunden-Alarm.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Use @CLAUDE.md und @MDs/aufbau.md.
>
> Programmiere den kompletten Code für unser Projekt.
>
> Was wir wollen: Ein mini Sicherheitssystem/Doorlock/Access Lock.
> Der Buzzer soll einen Alarmton abspielen, wenn der Motion sensor ausgelöst
> ist. Man soll die Alarmanlage mit einem Pin (später auch mit rfid, aber das
> ist nur eine Idee für ein feature wenn alles läuft) entschärfen können und
> auch wieder mit dem Pin scharf schalten können. Das Display soll im scharfen
> zustand einen Totenkopf anzeigen, wenn man Pin eingibt sollen anstelle des
> Pins nur Sternchen "*" angezeigt werden, die Eingabe des Pins soll man mit
> "#" bestätigen können. Bei richtigem Pin soll ein heller angenehmer
> Bestätigungston kommen, Bei Falsch eingabe ein Rauer längerer Ton (3sek).
> Bei 3 facher fehleingabe soll der Alarm der Anlage ertönen.
> Im Entsperrten zustand soll das Display ein Herz anzeigen.
>
> Im Unscharfen zustand soll der Motion Sensor natürlich keinen Alarm auslösen,
> nur wenn die Anlage scharf ist.
> Der Alarm soll extrem laut und schrill sein, er soll 30 sekunden dauern.

</details>

**Ergebnis**
- Zustandsautomat: Unscharf → Ausgangsverzögerung → Scharf → Alarm
- PIN-Eingabe mit `*`-Maske, Bestätigung mit <kbd>#</kbd>, Löschen mit <kbd>*</kbd>
- Nicht blockierende Töne: heller Doppelton, rauer Fehlerton, Sirenen-Sweep 30 s
- **Von der KI ergänzt:** 10 s Ausgangsverzögerung, damit man sich beim Verlassen des Raums nicht selbst auslöst

> [!WARNING]
> **Offen:** Der Sketch konnte von der KI nicht kompiliert werden. Bauen und Testen in der Arduino IDE lag bei uns.

<sub>📄 [`alarm_system.ino`](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Code/alarm_system/alarm_system.ino) · 🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#1-prompt--auftrag-komplette-firmware)</sub>

### 🐞 Prompt 2 — Display zeigt Pixelmüll

**Problem:** Das Display zeigt weder Herz noch Totenkopf, nur der Sekunden-Countdown ist zu erahnen.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Das Display bugt ein wenig, es zeigt weder das herz, noch einen totenkopf
> oder ähnliches an. Auch der Code etc. wird nicht richtig angezeigt. man kann
> die sekundne timer erahnen, aber das wars. Das display hat diese specs:
>
> - Module dimensions: 36 mm x 34 mm x 3 mm
> - Dot Matrix: 128 x 64
> - Pixel size: 0.21 mm × 0.21 mm
> - Pixel pitch: 0.23 mm × 0.23 mm
> - Display Mode: Passive Matrix
> - Duty: 1/64 Duty
> - Display Color: Blue
> - Interface: I2C
> - Power consumption: Less then 11mA
> - Size: 1.3 inch

</details>

**Ergebnis**
- **Ursache:** zu wenig Arbeitsspeicher. Der Uno hat 2048 Byte, das Display belegt allein 1024. Der Stack lief in den Display-Puffer.
- Neuer isolierter Test [`display_test.ino`](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Code/display_test/display_test.ino), der den freien SRAM ausgibt
- Firmware sparsamer: alle Texte mit `F()` im Flash, kein `snprintf`, keine Textpuffer

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#2-prompt--display-zeigt-pixelmüll)</sub>

### 📝 Prompt 3 — Dokumentation

**Wir wollten:** alle Prompts und Antworten als Dokumentation festhalten.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Packe alle Prompts von mir und deine antworten in einer .md datei. wir
> brauchen das als dokumentation

</details>

**Ergebnis**
- Das Protokoll [`entwicklungsverlauf.md`](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md). Es wird seitdem bei jeder Änderung fortgeschrieben und ist die Grundlage dieser Seite.

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#3-prompt--dokumentation)</sub>

### 🐞 Prompt 4 — Neustarts beim Scharfschalten, Text soll weg

**Problem:** Nach einmal Scharf- und Unscharfschalten wird die richtige PIN als falsch erkannt. Außerdem soll das Display nur Symbole zeigen, und der Countdown ist abgeschnitten.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Funktioniert soweit.
>
> 1. Sehr oft, nachdem es einmal armed und disarmed wurde kann man es nicht
>    erneut armen. Es zeigt im serial pin wrong an obwohl dieser richtig
>    eingegeben wurde:
>
>    ```
>    free SRAM: 205
>    [PIN] wrong 1
>    [PIN] correct
>    [STATE] arming - exit de=== Alarm system ready (disarmed) ===
>    PIN + '#' arms / disarms, '*' clears the entry.
>    free SRAM: 205
>    [PIN] wrong 1
>    ```
>
> 2. Entferne den Text bei den Symbolen, es soll nur Totenkopf oder Herz ohne
>    Text angezeigt werden. Der Sekundentimer ist etwas zu groß, die hälfte der
>    Zahl verschwindet weil es über den display rand hinaus geht.

</details>

**Ergebnis**
- **Diagnose aus unserem Log:** Die Zeile bricht mitten im Wort ab, danach erscheint wieder der Startbildschirm. Der Arduino startet also neu, weil nur 205 Byte SRAM frei sind.
- Keypad-Library entfernt, die Tastenmatrix wird selbst gescannt (spart ~120 Byte)
- Display zeigt nur noch Symbole. Der Countdown ragte unten über den Rand und sitzt jetzt höher.

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#4-prompt--resets-beim-scharfschalten-text-soll-weg)</sub>

### 💡 Prompt 5 — Kollisionserkennung und Rechtevergabe bei RFID

**Frage:** Was meint unsere Lehrerin mit „Kollisionserkennung“ und „Rechtevergabe“ bei RFID?

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Erkläre uns was unsere Lehrerin mit Kollisionserkennung und Rechtevergabe im
> bezug auf RFID meint

</details>

**Ergebnis**

| Begriff | Ebene | Bei uns |
|---|---|---|
| **Kollisionserkennung** | Protokoll (ISO 14443A): Liegen mehrere Karten im Feld, fragt der Leser die UID Bit für Bit ab, bis genau eine Karte übrig bleibt | erledigt die MFRC522-Library, `PICC_HaltA()` schickt die gelesene Karte schlafen |
| **Rechtevergabe** | Anwendung: Wer darf was? | damals nur eine feste Liste erlaubter Karten im Code |

Bewusst nur erklärt, nicht umgesetzt. Die Umsetzung folgte mit Prompt 6.

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#5-prompt--kollisionserkennung-und-rechtevergabe-bei-rfid)</sub>

### 💻 Prompt 6 — Rechtevergabe umsetzen: Karten außerhalb des Codes verwalten

**Wir wollten:** Karten hinzufügen und sperren können, ohne den Code zu ändern. Erst planen, dann umsetzen.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Thema Rechtevergabe. Man soll die uids außerhalb des Codes verändern, bzw.
> sperren oder hinzufügen können. Wie könnte man das lösen. Plane erst

</details>

**Ergebnis**
- 💬 **Rückfrage der KI** zur Bedienung. Unsere Entscheidung: nur über Keypad und Display (kein PC), Löschen statt Sperrliste
- Karten liegen im **EEPROM** und überstehen ein neues Hochladen, maximal 8 Karten
- **Admin-Menü:** <kbd>A</kbd> + Admin-PIN, dann <kbd>1</kbd> Karte anlernen (einfach auflegen) und <kbd>2</kbd> Liste durchblättern / mit <kbd>D</kbd> löschen
- Eine falsche Admin-PIN zählt als Fehlversuch (Schutz gegen Durchprobieren)

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#6-prompt--rechtevergabe-umsetzen-uids-außerhalb-des-codes-verwalten)</sub>

---

## 📆 22.09.2026 · RFID-Reset

### 💻 Prompt 7 — RFID-Reset

**Anlass:** Die Lehrerin hat bei einer anderen Gruppe angemerkt, dass sich das RFID-Modul aufhängen kann.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Unsere Lehrerin hat bei einer anderen Gruppe angemerkt, dass sie keinen
> RFID-Reset haben, da sich das RFID-Modul wohl öfters mal aufhängen kann.
> Wie könnten wir sowas bei uns einbauen, bzw. ist das überhaupt nötig? Falls
> ja könnte man da ja auch z. B. den Buchstaben B beim Tastenfeld setzen.

</details>

**Ergebnis**
- 💬 **Rückfrage der KI:** manuell, automatisch oder gar nicht? Unsere Entscheidung: nur manuell
- Taste <kbd>B</kbd> im Zustand Unscharf startet den Leser neu und prüft danach, ob er wieder antwortet (OK- oder Fehlerton)
- Reine Software-Lösung, die Reset-Leitung war schon verdrahtet

> [!WARNING]
> **Offen:** am echten Aufbau testen, ob <kbd>B</kbd> einen hängenden Leser wirklich wiederbelebt.

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#7-prompt--rfid-reset-22092026)</sub>

---

## 📆 23.09.2026 · README, 3D-Modell und Gehäuse

### 🎨 Prompt 8 — 3D-Animationen und neue README

**Anlass:** Das Repository einer befreundeten Gruppe ([LF7-MiniCasino](https://github.com/BBZ-AIFS51/LF7-MiniCasino)) hatte animierte 3D-Grafiken. So etwas wollten wir auch.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Schaue dir dieses Github Repo von einem freund an:
> https://github.com/BBZ-AIFS51/LF7-MiniCasino
>
> Ich möchte das in dem Github repo von diesem Projekt auch so coole 3d
> animationen wie bei denen sind. Verwende dafür unsere dokumentation. Dabei
> kannst du Auch gleich die README unseres Projekts einmal komplett überarbeiten

</details>

**Ergebnis**
- Drei animierte SVG-Grafiken für die README: Banner, Zustandsautomat, Verdrahtung
- **Interaktives 3D-Modell** im Browser (three.js). Die Firmware-Logik ist nach JavaScript übertragen, Tasten, Karten und Bewegungsmelder sind anklickbar.
- Veröffentlichung über GitHub Pages, README komplett neu

<p align="center"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/docs/how-it-works.svg" alt="Animierter Zustandsautomat aus der README" width="85%"></p>

<sub>▶ [3D-Modell öffnen](https://bbz-aifs51.github.io/LF7-Projekt_GAS/) · 🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#8-prompt--3d-animationen-und-neue-readme-23092026)</sub>

### 🎨 Prompt 9 — README, Grafiken und 3D-Modell auf Englisch

**Wir wollten:** README und 3D-Modell auf Englisch, damit das Repository auch international verständlich ist.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Ändere die Readme auf englisch
>
> Ja stelle auch den viewer auf englisch um und pushe alles dann

</details>

**Ergebnis**
- README, alle drei SVG-Grafiken und die komplette Oberfläche des 3D-Modells übersetzt
- Die deutschen Dokumente bleiben deutsch und sind in der README als „(German)“ markiert

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#9-prompt--readme-grafiken-und-viewer-auf-englisch-23092026)</sub>

### 📦 Prompt 10 — Gehäuse für den 3D-Druck

**Wir wollten:** ein Gehäuse für den 3D-Druck, ohne Vorerfahrung. Der Bewegungsmelder muss auf der anderen Seite der Tür sitzen, damit er nicht schon beim Entsperren auslöst.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Plane und entwerfe ein Gehäuse. Das Gehäuse soll 3D gedruckt werden. Ich habe
> 0 Erfahrung was sowas angeht.
>
> Wichtig ist, dass der Bewegungssensor auf der anderen seite sein muss, also
> quasi ist alles vorne an einer tür/Türrahmen und auch der anderen seite ist
> der bewegungssensor, sodass er halt erst was erkennt wenn man den raum
> betritt und nicht auslöst wenn man nur an den türrahmen rantritt um es zu
> entsperren.
>
> Plane erst das Gehäuse, dann entwerfe es

</details>

**Ergebnis**
- **Zwei Gehäuse, ein Kabel:** Bedienteil außen (90 × 176 × 45 mm), Sensorteil innen. Der Bewegungsmelder sieht nicht durch die Wand.
- Parametrisches OpenSCAD-Modell, alle Maße als Variablen
- Druckteile ohne Stützstrukturen, dazu eine Einsteiger-Anleitung: Nachmessen, Slicen, Einkaufsliste, Zusammenbau

> [!WARNING]
> **Offen:** Die Modulmaße stammen aus Datenblättern und sind nicht nachgemessen. Gedruckt ist noch nichts.

<sub>📄 [`gehaeuse.md`](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/gehaeuse.md) · 🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#10-prompt--gehäuse-für-den-3d-druck-23092026)</sub>

---

## 📆 29.09.2026 · Der Sensor dreht sich zur Tür

### 📦 Prompt 11 — Sensor schräg zur Tür

**Wir wollten:** Der Sensor soll leicht angewinkelt sitzen und den ganzen Eingang abdecken.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Passe montage.svg so an, dass der Sensor den Eingang abschirmt (grob im
> Bild angezeichnet). Passe außerdem sensor.png und die 3D-Dateien so an,
> dass der Sensor ein wenig angewinkelt an der Wand sitzt, sodass er den
> kompletten Eingang abschirmt.

</details>

**Ergebnis**
- Neues Druckteil: **Keil mit 30°**, auf den das Sensorteil geschraubt wird
- Montageskizze angepasst, das Türscharnier liegt jetzt auf der anderen Seite (sonst stünde die offene Tür im Sichtfeld)

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#11-prompt--sensor-schräg-zur-tür-29092026)</sub>

### 📦 Prompt 12 — Sensor noch stärker zur Tür

**Wir wollten:** noch mehr Abdeckung der Tür. Der Erfassungsbereich soll sich stark mit der Wand überschneiden.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Noch mehr die Tür abdecken, sodass sich der Sensorbereich stark mit der
> Wand überschneidet.

</details>

**Ergebnis**
- Keil von 30° auf **60°**. Die türseitige Kante des Erfassungsbereichs läuft jetzt ca. 25° in die Wand hinein.

<table>
  <tr>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/Gehaeuse/bilder/montage.svg" alt="Montage von oben mit Erfassungsbereich"><br><sub>Draufsicht: Erfassungsbereich</sub></td>
    <td align="center" width="50%"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/Gehaeuse/bilder/sensor.png" alt="Sensorteil auf dem 60-Grad-Keil"><br><sub>Sensorteil auf dem 60°-Keil</sub></td>
  </tr>
</table>

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#12-prompt--sensor-noch-stärker-zur-tür-29092026)</sub>

---

## 📆 30.09.2026 · Das Gehäuse kommt ins 3D-Modell

### 🎨 Prompt 13 — Vorschaubilder, Gehäuse im 3D-Modell, Social Preview

**Wir wollten:** schönere Vorschaubilder, das Gehäuse im 3D-Modell (durchsichtig oder umschaltbar) und ein Vorschaubild für GitHub.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> 1. Überarbeite Optisch nochmal die Vorschauen für das 3D-Druck Modell.
> 2. Ergänze beim 3D-Modell im Browser noch einen Tab, in welchem das ganze
>    nicht nur lose da liegt, sondern auch im Gehäuse ist. Das Gehäuse soll bei
>    diesem Modell dann quasi durchsichtig oder umschaltbar sein
> 3. Erstelle ein Passendes Social Media Preview nach den vorgaben von gitbhub

</details>

**Ergebnis**
- Neuer Tab **Enclosure** im 3D-Modell, gebaut aus den echten STL-Dateien. Das Gehäuse lässt sich massiv, durchsichtig oder ausgeblendet zeigen und aufklappen.
- Alle Gehäusebilder neu gerendert, dazu ein neues Bild der Druckplatte
- Social Preview im GitHub-Format (1280 × 640 px)

<sub>▶ [Enclosure-Tab öffnen](https://bbz-aifs51.github.io/LF7-Projekt_GAS/#enclosure) · 🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#13-prompt--vorschaubilder-gehäuse-im-3d-viewer-social-preview-30092026)</sub>

### 🎨 Prompt 14 — Banner und Social Preview mit Gehäuse

**Wir wollten:** Auch Banner und Social Preview sollen das Gerät im Gehäuse zeigen.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> dann aktualisiere auch docs/banner.svg, sodass auch dort sowie auf dem social
> preview banner das ganze im gehäuse drauf ist

</details>

**Ergebnis**
- Das Banner zeigt das Bedienteil im Gehäuse und daneben das Sensorteil auf dem Keil, die Animation läuft wie vorher
- Social Preview mit massivem Gehäuse

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#14-prompt--banner-und-social-preview-mit-gehäuse-30092026)</sub>

### 🎨 Prompt 15 — Holo-Look für Banner und Social Preview

**Wir wollten:** das Gehäuse durchsichtig zeigen, wie im X-ray-Modus des 3D-Modells.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Mace es so im holo look, also durchsichtig wie auf dem social preview
> *(dazu ein Screenshot des Social Preview mit dem durchsichtigen X-ray-Gehäuse)*

</details>

**Ergebnis**
- Das Banner ist jetzt ein Render aus dem 3D-Modell mit durchsichtigem Gehäuse. Die Animation liegt als eigene Ebene passgenau darüber.
- Das Banner wird per Skript erzeugt (`node tools/render.mjs banner`)

<p align="center"><img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/docs/social-preview.png" alt="Social Preview im Holo-Look" width="70%"></p>

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#15-prompt--holo-look-für-banner-und-social-preview-30092026)</sub>

---

## 📆 06.10.2026 · Feinschliff und Wiki

### 🐞 Prompt 16 — Falsche Eingabe bricht den Alarm ab

**Problem:** Gibt man während des Alarms eine falsche PIN ein oder hält eine falsche Karte vor, kommt kurz der Fehlerton, danach ist die Sirene aus.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Wenn der Alarm ausgelöst wurde und man einen Falschen Code oder Falsche
> karte eingibt. Dann geht kurz der Buzzer mit dem "Falsch" Ton, der alarm
> geht aber nicht weiter danach.
>
> Der Alarm soll während die Anlage ausgelöst ist natürlich nicht unterbrochen
> oder abgebrochen werden können, außer durch die eingabe des richtigen
> Codes/Karte

</details>

**Ergebnis**
- **Ursache:** Der Fehlerton hat die Sirene ersetzt. Nach seinem Ende war Stille, obwohl die Anlage noch im Alarm war.
- **Fix:** Während des Alarms werden falsche Eingaben ignoriert. Nur die richtige PIN oder eine bekannte Karte beendet ihn.
- Das 3D-Modell verhält sich gleich (Logik dort mitgezogen)

> [!WARNING]
> **Offen:** nicht kompiliert und nicht am Aufbau getestet.

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#16-prompt--falsche-eingabe-bricht-den-alarm-ab-06102026)</sub>

### 📝 Prompt 17 — Projekt-Wiki

**Wir wollten:** die Wiki-Seite des Repositorys sinnvoll nutzen: erst Vorschläge, dann ein Plan, dann die Umsetzung als saubere Projektdokumentation.

<details>
<summary>📝 Prompt im Wortlaut</summary>

> Wiki page ist erstellt. Tob dich aus.
>
> Plane erst genau was du reinpacken willst, damit nichts vergessen wird.
> Packe platzhalter für dinge rein die wir später reinschreiben sollen. Halte
> dich an die vorgaben der claude.md im repository.
>
> Die Reflexion schreiben wir später, packe einen platzhalter rein
> Der Entwicklungsverlauf aus entwicklungsverlauf.md ist wichtig. Er soll schön
> visualisiert in der Wiki auftauchen.

</details>

**Ergebnis**
- Dieses Wiki: 8 Seiten mit Seitenleiste und Fußzeile
- Diagramme direkt im Wiki (Mermaid): Zeitleiste, Gantt, Zustandsautomat, Systemüberblick
- Platzhalter (✏️ TODO) für alles, was nur das Team wissen kann: Team, Kosten, Fotos, Reflexion

<sub>🔗 [Vollständiger Eintrag](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/MDs/entwicklungsverlauf.md#17-prompt--projekt-wiki-06102026)</sub>

---

<p align="center"><sub>Wie wir mit der KI gearbeitet haben und was wir selbst geprüft haben: <a href="KI-Einsatz">🤖 KI-Einsatz</a></sub></p>
