# Fotos, die noch ersetzt werden müssen

Platzhalter-Fotografie für das Redesign der Startseite (ES/EN). Eigene Fotos von
OpenFauna-Projekten gab es zum Zeitpunkt dieses Redesigns noch nicht — dies ist
lizenzfreies Stockmaterial, das sobald wie möglich durch echte Fotos ersetzt
werden sollte (eigene Kolonie-/Futterstelle-/Freiwilligen-Fotos).

## Hero-Foto (`assets/photos/hero.jpg` / `hero.webp`)

- **Motiv:** Gruppe streunender Katzen frisst an einer Futterstelle am Hafen/Meer.
- **Quelle:** Pexels, Foto-ID 34465525
  https://www.pexels.com/photo/group-of-stray-cats-feeding-by-the-seaside-34465525/
- **Lizenz:** [Pexels License](https://www.pexels.com/license/) — kostenlos für
  kommerzielle und nicht-kommerzielle Nutzung, keine Namensnennung gesetzlich
  verpflichtend. Die Nennung in der Fußzeile der Seite erfolgt trotzdem, als
  Geste gegenüber dem*der Fotograf*in.
- **Bearbeitung:** auf 1600 px Breite verkleinert, als WebP (primär) und JPEG
  (Fallback über `<picture>`) komprimiert exportiert. Original-Download wurde
  nicht ins Repo übernommen (nur die komprimierten Exporte).
- **Status:** **Platzhalter.** Bitte durch ein echtes Foto einer OpenFauna-
  Kolonie, Futterstelle oder Freiwilligen-Aktion ersetzen, sobald eins
  verfügbar ist, und diese Datei dann entsprechend aktualisieren oder löschen.

## Ersetzen

1. Eigenes Foto als `assets/photos/hero.jpg` (und optional `.webp`) ablegen,
   gleiche Ausschnitts-Logik (Breitformat, ca. 4:3, Motiv mittig/unten im Bild,
   da oben/unten beschnitten werden kann).
2. `alt`-Text in `index.html` / `en/index.html` auf das neue Motiv anpassen.
3. Credit-Zeile im Footer beider Seiten entfernen oder durch den neuen
   Fotocredit ersetzen.
4. Diese Datei löschen oder für das nächste Platzhalter-Foto aktualisieren.
