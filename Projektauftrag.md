# 📋 Projektauftrag

Worum es im Projekt geht, was gefordert war und was bewusst nicht dazugehört.

## Ausgangslage

> [!NOTE]
> ✏️ **TODO (Team):** 2–3 Sätze zur Ausgangslage. Zum Beispiel: In welchem
> Rahmen ist das Projekt entstanden (Lernfeld 7, Zeitraum, Gruppenarbeit)?
> Welche Bauteile wurden gestellt, welche selbst besorgt? Warum habt ihr euch
> für eine Alarmanlage entschieden?

## Auftrag

> [!NOTE]
> ✏️ **TODO (Team):** Den Projektauftrag der Lehrkraft hier im Wortlaut
> einfügen (falls es einen schriftlichen Auftrag gibt), als Zitat:
>
> `> Auftragstext …`

**Unsere Projektidee in einem Satz:** Ein Mini-Sicherheitssystem für eine Tür,
das sich per PIN oder RFID-Karte scharf und unscharf schalten lässt und bei
Bewegung im Raum Alarm gibt.

## Anforderungen

Die Muss-Anforderungen stammen aus unserer ersten Beschreibung des Systems
([Entwicklungsverlauf, Prompt 1](Entwicklungsverlauf#-prompt-1--auftrag-komplette-firmware)).
Die Kann-Anforderungen sind im Lauf des Projekts dazugekommen, teils als
Anregung der Lehrkraft.

### Muss

| # | Anforderung | Status |
|:---:|---|:---:|
| M1 | Scharf- und Unscharfschalten mit einer PIN am Keypad, Bestätigung mit <kbd>#</kbd> | ✅ |
| M2 | PIN wird bei der Eingabe nur als `*` angezeigt | ✅ |
| M3 | Bewegungsmelder löst **nur im scharfen Zustand** Alarm aus | ✅ |
| M4 | Alarm: laut und schrill, 30 Sekunden | ✅ |
| M5 | Richtige PIN: heller Bestätigungston · falsche PIN: rauer, langer Ton | ✅ |
| M6 | 3 Fehleingaben lösen den Alarm aus | ✅ |
| M7 | Display: Totenkopf im scharfen Zustand, Herz im unscharfen Zustand | ✅ |

### Kann

| # | Anforderung | Herkunft | Status |
|:---:|---|---|:---:|
| K1 | Zweiter Weg zum Scharf-/Unscharfschalten: RFID-Karte | eigene Idee | ✅ |
| K2 | Ausgangsverzögerung, damit man nach dem Scharfschalten den Raum verlassen kann | Vorschlag von Claude Code | ✅ |
| K3 | Rechtevergabe: Karten ohne PC anlernen und löschen (Admin-Menü) | Lehrkraft | ✅ |
| K4 | RFID-Reset, falls der Kartenleser hängt | Lehrkraft | ✅ |
| K5 | 3D-gedrucktes Gehäuse, Bewegungsmelder getrennt im Raum | eigene Idee | 🟡 entworfen |
| K6 | Interaktives 3D-Modell im Browser | eigene Idee | ✅ |

> [!NOTE]
> ✏️ **TODO (Team):** Status von K5 aktualisieren, sobald das Gehäuse gedruckt
> ist. Fehlen Anforderungen aus dem Auftrag der Lehrkraft? Dann ergänzen.

## Abgrenzung

Bewusst **nicht** Teil des Projekts:

- keine Netzwerkanbindung, keine App, keine Benachrichtigung aufs Handy
- keine Protokollierung, wer wann welche Karte benutzt hat
- nur eine Berechtigungsstufe pro Karte (jede gespeicherte Karte darf scharf
  und unscharf schalten), siehe [Entwicklungsverlauf, Prompt 5](Entwicklungsverlauf#-prompt-5--kollisionserkennung-und-rechtevergabe-bei-rfid)
- keine Notstromversorgung, kein Sabotagekontakt am Gehäuse

## Rahmenbedingungen

| | |
|---|---|
| **Mikrocontroller** | Arduino Uno R3: 2 KB Arbeitsspeicher, davon belegt das Display allein die Hälfte |
| **Anschlüsse** | Bis auf die serielle Schnittstelle sind alle Pins belegt, Erweiterungen (z. B. SD-Karte) passen nicht mehr |
| **Umfang** | Schulprojekt: lieber wenige Funktionen, die sauber laufen |
| **Zeitraum** | ✏️ TODO (Team): Projektstart und Abgabetermin eintragen |
