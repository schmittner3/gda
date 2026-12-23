# Verkabelung der Gegendruckabfüllanlage

Stand: 23.12.2026. Vorschlag, noch nicht vollständig aufgebaut. Offene Punkte stehen am Ende.

## Übersicht

| Baugruppe | Versorgung | Hinweis |
|---|---|---|
| Arduino Mega 2560 | 10,8 V an Vin | Vin verträgt 7 bis 12 V |
| 16-Kanal-Relaisboard | 10,8 V an DC+ / DC- | erzeugt seine 5 V selbst (LM2596) |
| 12 Magnetventile (12 V DC, stromlos geschlossen) | 10,8 V über Relaiskontakte | 10 % unter Nennspannung, Datenblatt prüfen |
| 4 Status-LEDs + Not-Aus-LED | direkt vom Arduino-Pin | Vorwiderstand, siehe unten |

Alle Massen (Netzteil −, Arduino GND, Relaisboard GND) sind miteinander verbunden.

Leitungen zum Arduino und zu den Ventilen **getrennt** direkt von den Netzteilklemmen führen (sternförmig). Sonst kann ein schaltendes Ventil den Arduino zurücksetzen. In die + Leitung zu den Ventilen gehört eine Sicherung.

## Pinbelegung Arduino Mega

| Funktion | Linie 1 | Linie 2 | Linie 3 | Linie 4 |
|---|---|---|---|---|
| Starttaster (gegen GND, interner Pull-up) | D22 | D23 | D24 | D25 |
| Füllstandssensor (Analog, interner Pull-up) | A0 | A1 | A2 | A3 |
| Status-LED | D26 | D27 | D28 | D29 |
| Relais Gas | D30 (K1) | D33 (K4) | D36 (K7) | D39 (K10) |
| Relais Bier | D31 (K2) | D34 (K5) | D37 (K8) | D40 (K11) |
| Relais Ablass | D32 (K3) | D35 (K6) | D38 (K9) | D41 (K12) |

| Funktion | Pin |
|---|---|
| Not-Aus-Eingang (gegen GND, interner Pull-up) | D2 |
| Not-Aus-LED | D42 |

Frei bzw. bewusst nicht belegt: Relais K13 bis K16, D0/D1 (USB-Seriell), D13 (Onboard-LED), D20/D21 (I²C, für ein späteres Display).

## Relaisboard („16 Relay module“)

Bauteile laut Foto: SRD-12VDC-SL-C-Relais, PC817-Optokoppler, 2x ULN2803, Spannungsregler LM2596-5.0.

- **DC+ / DC-**: Versorgung des Boards, hier 10,8 V. Die Relais ziehen ab ca. 9 V an.
- **Stiftleiste**: GND, IN1 bis IN16, 5 V. Die **5-V-Pins sind ein Ausgang** des Reglers auf dem Board und bleiben frei.
- Vom Arduino werden nur **GND und IN1 bis IN12** verbunden.
- **Schaltlogik noch prüfen:** Board an 10,8 V, GND mit Arduino-GND verbinden, IN1 kurz an GND halten. Klickt das Relais, ist das Board aktiv-Low. Dann muss die Firmware die Relais-Pins vor `pinMode(OUTPUT)` auf HIGH setzen, damit beim Start kein Ventil kurz öffnet.

## Magnetventile

Je Ventil:

```
Netzteil +10,8 V ──(Sicherung)──► COM (Relais)
                                  NO  (Relais) ──► Ventil +
Netzteil −  ◄──────────────────────────────────── Ventil −
```

Mit dem NO-Kontakt ist das Ventil zu, wenn das Relais abgefallen ist.

### Freilaufdioden

Eine Diode pro Ventil, **direkt an den Anschlüssen des Ventils**:

```
Ventil + ───┬──────── Spule ────────┬─── Ventil −
            │                       │
            └──|◄── Diode ──────────┘
          Kathode (Ring)        Anode
```

- **Ring (Kathode) an Ventil +**, Anode an Ventil −.
- Im Betrieb sperrt die Diode. Beim Abschalten fängt sie den Spannungsstoß der Spule ab und schont Relaiskontakte und Arduino.
- **1N4007** (1 A) bei Spulenwiderstand ab 12 Ω, darunter **1N5408** (3 A).
- Nur für Gleichstrom-Ventile. Bei AC-Ventilen wäre die Diode ein Kurzschluss.
- Prüfen, ob die Ventilstecker schon eine Schutzbeschaltung haben.

Strom ohne Datenblatt bestimmen: Spulenwiderstand messen, Strom = 12 V / Widerstand.

## Füllstandssensoren

Pro Linie ragt ein Metallstab von oben in die Flasche. Das Bier verbindet ihn mit dem Getränkedegen.

- **Getränkedegen an GND** (nicht an 5 V wie beim Raspberry Pi).
- **Sensorstab an A0 bis A3**, im Code mit `INPUT_PULLUP`. Kein externer Widerstand nötig.
- Trocken liest der Eingang ca. 5 V, erreicht das Bier den Stab, sinkt die Spannung. Die Schaltschwelle wird in der Firmware per `analogRead` festgelegt.
- Noch messen: Widerstand zwischen Stab und Degen, wenn beide im Bier stehen.

Hintergrund: Der Mega hat nur interne Pull-ups. Mit 5 V am Degen wäre ein externer Pull-down nötig.

## Starttaster

Taster zwischen Pin und GND, im Code `INPUT_PULLUP`. Gedrückt = LOW.

## Not-Aus

- Ziel: **Öffner** (ungedrückt geschlossen) zwischen D2 und GND, `INPUT_PULLUP`. Normal liest der Pin LOW; gedrückt oder bei Kabelbruch HIGH, und der Not-Aus löst aus.
- Noch prüfen, ob der Taster einen Öffner hat. Falls nicht: Kontaktblock tauschen.
- Vorerst wirkt der Not-Aus **nur über die Firmware**, die 12 V werden nicht getrennt. Das ersetzt keine Hardware-Abschaltung, falls der Arduino hängt. Langfristig ist eine Hardware-Lösung geplant.

## LEDs

Die LEDs werden direkt vom Arduino geschaltet: Pin → Vorwiderstand 220 Ω → LED-Anode, Kathode an GND (ca. 10 mA).

Ausnahme: Sind es die Leuchtringe in den Metalltastern, haben diese oft einen eingebauten Widerstand für 12 V. Dann braucht es einen Treiber (z. B. ULN2803A) oder freie Relaiskanäle.

## Offene Punkte

- [ ] Relaisboard aktiv-Low oder aktiv-High? (Test oben)
- [x] Spulenwiderstand der Ventile: ca. 20 Ω gemessen (23.12.2026), also ca. 0,55 A bei 10,8 V; 1N4007 reicht
- [ ] Netzteil: mindestens 5 A nötig (bis zu 8 Ventile gleichzeitig offen), Typenschild prüfen
- [ ] Ventile bei 10,8 V: öffnen sie zuverlässig unter Druck?
- [ ] Not-Aus: Öffner vorhanden?
- [ ] LED-Typ: einfache LED oder Leuchtring im Taster?
- [ ] Widerstand Bier zwischen Sensorstab und Degen
- [ ] Maximale Fülldauer im Wassertest messen
