# GDA – Gegendruckabfüllanlage für Bier

Steuerung einer 4-Linien-Gegendruckabfüllanlage mit Arduino Mega 2560. Sprache im Projekt: Deutsch.

## Aufbau des Repos

- `GDA/` – PlatformIO-Projekt (Env `megaatmega2560`), Firmware in `GDA/src/`. Bisher nur die leere Vorlage.
- `GDA-2` – alte Steuerung für einen Raspberry Pi (Python). Referenz für Ablauf und Zeiten, wird nicht mehr ausgeführt. Ihre Pinnummern sind Pi-Nummern und gelten nicht für den Mega.
- `docs/verkabelung.md` – Verkabelung, Pinbelegung und offene Hardware-Fragen. **Maßgeblich für alle Pins.**

## Bauen und Hochladen

Im Ordner `GDA/`:

```
pio run                 # bauen
pio run -t upload       # hochladen
pio device monitor      # serielle Ausgabe
```

## Hardware in Kürze

Pro Linie: Starttaster, Status-LED, Füllstandssensor (Metallstab, Degen an GND) und drei Magnetventile (Gas, Bier, Ablass), alle 12 V DC und stromlos geschlossen. Dazu ein Not-Aus-Taster mit LED. Die Ventile schaltet ein 16-Kanal-Relaisboard. Details in `docs/verkabelung.md`.

## Ablauf einer Füllung (aus `GDA-2`)

1. Starttaster gedrückt (Entprellung 0,5 s), Status-LED aus.
2. Ablass schließen, Gas öffnen. Nach **2 s** Gas schließen.
3. Nach **0,5 s** Bier öffnen. **2 s** danach Ablass öffnen.
4. Sensor meldet Füllstand: Bier schließen. Der Ablass bleibt offen (gewollt).
5. **3 s** später Status-LED an, Linie wieder bereit.

Zeiten gelten für alle Linien gleich.

Ergänzungen gegenüber `GDA-2`:
- **Zeitlimit** für das Bierventil, vorerst 120 s. Die Fülldauer jeder Füllung über die serielle Schnittstelle ausgeben, um das Limit später anzupassen.

## Not-Aus

- Not-Aus aktiv (Eingang HIGH: gedrückt oder Kabelbruch): an allen Linien Gas und Bier sofort zu, Ablass auf, laufende Füllungen abbrechen, Not-Aus-LED an.
- Das gilt, bis der Taster entriegelt ist. Danach bleiben alle Linien in Ruhe, bis ein Starttaster neu gedrückt wird (Taster muss zwischendurch losgelassen worden sein).
- Vorerst nur in Software umgesetzt, ohne Trennung der 12 V.

## Regeln für die Firmware

- Sicherheit vor Komfort: Im Zweifel Gas und Bier zu.
- Kein `delay()` im Ablauf. Jede Linie als eigener Zustandsautomat mit `millis()`, damit alle Linien parallel laufen und der Not-Aus jederzeit greift.
- Not-Aus wird in jedem Durchlauf von `loop()` zuerst geprüft und hat Vorrang vor allem anderen.
- Ausgänge beim Start in den sicheren Zustand bringen, bevor sie als `OUTPUT` geschaltet werden (Relaisboard ist vermutlich aktiv-Low, siehe Doku).
- Pins und Zeiten nur an einer Stelle als Konstanten definieren.
- Logik so trennen, dass sie sich ohne Hardware testen lässt (`pio test -e native`).

## Arbeitsweise

- Änderungen in kleinen Schritten, jeder Schritt ein eigener Commit.
- Vor dem Test an der Anlage: erst ohne Druck trocken, dann mit Wasser, zuletzt mit Druck und Bier.
- Offene Hardware-Fragen stehen in `docs/verkabelung.md`. Nicht raten, sondern nachfragen.
