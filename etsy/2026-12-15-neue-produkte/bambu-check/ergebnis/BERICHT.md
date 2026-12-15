# Bambu-Studio-Prüfung – Lithophanie schmal mit Klappfuß (Hund)

Geprüft am 15.12.2026 mit Bambu Studio 02.09.02.65 (Kommandozeile, ohne Oberfläche). Nichts gedruckt, nichts an einen Drucker gesendet.

## Fehler in der Original-3MF (Commit 232ff027)
In `3D/3dmodel.model` fehlt die Zeile `<metadata name="Application">BambuStudio-…</metadata>`.
Ohne sie liest Bambu Studio die Datei als fremde 3MF: **Platten-Aufteilung und Projekt-Einstellungen werden ignoriert**.
Folgen: nur 2 Platten (Kasten + Standfuß zusammen), Standard-Einstellungen, Lithophanie nicht weiß, ein Lauf stürzte ab.

`Lithophanie_schmal_Klappfuss_Hund_bambu_korrigiert.3mf` = gleiche Datei, nur diese eine Zeile ergänzt. Damit:

## Ergebnis (korrigierte Datei, P2S 0,4 mm, PLA Basic, 0,20 mm, 5 % Füllung)
| Platte | Inhalt | Druckzeit | Filament |
|---|---|---|---|
| 1 | Kasten (schwarz) | 1 h 45 min | 86,8 g schwarz |
| 2 | Standfuß (schwarz) | 16 min | 6,5 g schwarz |
| 3 | Deckel: Rahmen schwarz + Lithophanie weiß | 4 h 09 min | 18,4 g schwarz + 43,7 g weiß |

- Alle 3 Platten ohne Fehler und ohne Warnung geslict.
- Keine Teile außerhalb des Druckbereichs, keine Stützen nötig/benutzt.
- Alle Netze geschlossen (mannigfaltig), keine kaputten Dreiecke.
- Platte 3: 16 Farbwechsel (AMS nötig, verlängert die Druckzeit spürbar).
- Gesamt: ca. 6 h 10 min, ca. 155 g.

Vorschaubilder: `plate_1.png`, `plate_2.png`, `plate_3.png` (aus der geslicten 3MF).
