# 📅 Zeitplan

Wie das Projekt geplant war und wie es tatsächlich gelaufen ist.

## Geplanter Ablauf (Soll)

> [!NOTE]
> ✏️ **TODO (Team):** Gab es zu Beginn eine Planung? Dann hier eintragen.
> Wenn nicht, ehrlich schreiben: „Es gab keine formale Planung, wir sind
> schrittweise vorgegangen.“ Das ist auch ein guter Punkt für die
> [Reflexion](Fazit-und-Reflexion).

| Phase | geplant bis | tatsächlich fertig |
|---|---|---|
| Idee und Anforderungen | ✏️ TODO | ✏️ TODO |
| Bauteile besorgen und Aufbau | ✏️ TODO | ✏️ TODO |
| Firmware Grundfunktion | ✏️ TODO | 08.09.2026 |
| Erweiterungen (RFID, Admin-Menü) | ✏️ TODO | 22.09.2026 |
| Gehäuse | ✏️ TODO | ✏️ TODO (Druck) |
| Dokumentation und Präsentation | ✏️ TODO | ✏️ TODO |

## Tatsächlicher Ablauf (Ist)

Rekonstruiert aus dem [Entwicklungsverlauf](Entwicklungsverlauf) und der
Git-Historie. „P“ steht für die Nummer des Prompts im Entwicklungsverlauf.

```mermaid
gantt
    title Projekt GAS – tatsächlicher Ablauf
    dateFormat YYYY-MM-DD
    axisFormat %d.%m.
    tickInterval 1week
    todayMarker off

    section Firmware
    Firmware und Admin-Menü (P1–P6)     :done, 2026-09-08, 2026-09-22
    RFID-Reset (P7)                     :done, 2026-09-22, 1d
    Bugfix Alarm (P16)                  :done, 2026-10-06, 1d

    section Darstellung
    README, Grafiken, 3D-Modell (P8–P9) :done, 2026-09-23, 1d
    Gehäuse im 3D-Modell, Banner (P13–P15) :done, 2026-09-30, 1d

    section Gehäuse
    Planung und Entwurf (P10)           :done, 2026-09-23, 1d
    Sensor-Keil (P11–P12)               :done, 2026-09-29, 1d

    section Dokumentation
    Repository angelegt                 :milestone, 2026-09-22, 0d
    Projekt-Wiki (P17)                  :active, 2026-10-06, 1d
```

> [!NOTE]
> Die Prompts 1–6 sind im Protokoll nicht einzeln datiert. Laut Kopf des
> Entwicklungsverlaufs fand die erste Sitzung am 08.09.2026 statt, Prompt 7 ist
> vom 22.09.2026. Der Balken zeigt deshalb den ganzen Zeitraum dazwischen.
>
> ✏️ **TODO (Team):** Falls ihr die genauen Tage noch wisst, Balken aufteilen.
> Außerdem fehlen Phasen, die nicht im Protokoll stehen: Hardware-Aufbau,
> Bring-up-Test, RFID-Umbau der Verdrahtung, Gehäuse-Druck. Format für einen
> neuen Balken: `Name :done, 2026-09-15, 2d`

## Meilensteine

| Datum | Meilenstein |
|---|---|
| ✏️ TODO | Projektstart, Bauteile vollständig |
| ✏️ TODO | Alle Bauteile laufen einzeln (`hardware_test`) |
| 08.09.2026 | Erste komplette Firmware: Zustandsautomat, PIN, Töne, Herz und Totenkopf |
| ✏️ TODO | RFID-Leser verdrahtet, Karten schalten scharf und unscharf |
| 22.09.2026 | Repository auf GitHub, Admin-Menü und RFID-Reset fertig |
| 23.09.2026 | Neue README mit Animationen, 3D-Modell online, erster Gehäuse-Entwurf |
| 29.09.2026 | Gehäuse mit 60°-Keil für den Bewegungsmelder |
| 30.09.2026 | Gehäuse im 3D-Modell, Banner und Social Preview |
| 06.10.2026 | Bugfix: Falsche Eingabe bricht den Alarm nicht mehr ab · Projekt-Wiki |
| ✏️ TODO | Gehäuse gedruckt und montiert |
| ✏️ TODO | Abgabe und Präsentation |
