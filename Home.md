<p align="center">
  <img src="https://raw.githubusercontent.com/BBZ-AIFS51/LF7-Projekt_GAS/main/docs/banner.svg" alt="Projekt GAS: Mini-Sicherheitssystem mit Keypad, RFID-Leser und Bewegungsmelder" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Arduino-Uno_R3-00979D?logo=arduino&logoColor=white" alt="Arduino Uno R3">
  <img src="https://img.shields.io/badge/LF07-Cyber--physische_Systeme-4c1" alt="LF07">
  <img src="https://img.shields.io/badge/3D--Druck-OpenSCAD-F9D72C?logo=openscad&logoColor=black" alt="OpenSCAD">
  <img src="https://img.shields.io/badge/mit_KI-Claude_Code-D97757?logo=anthropic&logoColor=white" alt="Claude Code">
  <img src="https://img.shields.io/badge/Lizenz-MIT-blue" alt="MIT-Lizenz">
</p>

# Projekt GAS – Mini-Sicherheitssystem

Eine kleine Alarmanlage auf einem Arduino Uno R3, gebaut im Lernfeld 7. Scharf-
und unscharf geschaltet wird mit einer PIN am 4x4-Keypad oder mit einer
RFID-Karte. Ist die Anlage scharf, löst der Bewegungsmelder eine 30-sekündige
Sirene aus. Das OLED zeigt nur Symbole: ein Herz (unscharf), einen Totenkopf
(scharf) und einen blinkenden Totenkopf (Alarm). Karten werden direkt am Gerät
angelernt, ganz ohne PC(Computer).

Dieses Wiki ist die **Projektdokumentation**: Auftrag, Team, Planung, Kosten,
Ablauf und Reflexion. Die technischen Details (Code, Verdrahtung, Gehäuse)
liegen im [Repository](https://github.com/BBZ-AIFS51/LF7-Projekt_GAS) und werden
von hier aus verlinkt.

<p align="center">
  <a href="https://bbz-aifs51.github.io/LF7-Projekt_GAS/"><b>▶ 3D-Modell im Browser ausprobieren</b></a>
  &nbsp;·&nbsp; <a href="https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Anleitung/Mini%20Security%20System%20Manual.pdf">Bedienungsanleitung (PDF)</a>
  &nbsp;·&nbsp; <a href="https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Schaltplan/SCHALTPLAN.png">Schaltplan</a>
  &nbsp;·&nbsp; <a href="https://github.com/BBZ-AIFS51/LF7-Projekt_GAS/blob/main/Code/alarm_system/alarm_system.ino">Firmware</a>
</p>

## Auf einen Blick

| **17** | **6** | **6** | **4** | **5** |
|:---:|:---:|:---:|:---:|:---:|
| Prompts im [Entwicklungsverlauf](Entwicklungsverlauf) | dokumentierte Sitzungen | Bauteile am Uno | Arduino-Sketches | Druckteile fürs Gehäuse |

> [!NOTE]
> ✏️ **TODO (Team):** Hier ein Foto oder GIF vom fertigen Gerät einfügen
> (z. B. Karte auflegen → Herz wird zum Totenkopf). Bild im Wiki-Repo unter
> `images/` ablegen und so einbinden:
> `<p align="center"><img src="images/geraet.gif" width="60%"></p>`

## Inhalt

| Seite | Worum es geht |
|---|---|
| 📋 [Projektauftrag](Projektauftrag) | Ausgangslage, Auftrag, Anforderungen und Abgrenzung |
| 👥 [Team und Rollen](Team-und-Rollen) | Wer hat was gemacht, welche Werkzeuge |
| 📅 [Zeitplan](Zeitplan) | Geplanter und tatsächlicher Ablauf, Meilensteine |
| 💶 [Kosten](Kosten) | Bauteile, Preise, Gesamtkosten |
| 🔧 [Umsetzung](Umsetzung) | Systemaufbau, Zustandsautomat, Projektphasen, Probleme und Lösungen |
| 🧭 [Entwicklungsverlauf](Entwicklungsverlauf) | Alle Prompts und Ergebnisse der Entwicklung als Zeitleiste |
| 🤖 [KI-Einsatz](KI-Einsatz) | Wie wir Claude Code eingesetzt haben und was wir selbst geprüft haben |
| 💭 [Fazit und Reflexion](Fazit-und-Reflexion) | Soll/Ist-Vergleich, Rückblick, Ausblick |
