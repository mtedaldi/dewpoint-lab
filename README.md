# DewPoint Lab

*Explore the physics of moist air.*

Ein interaktiver Feuchte-Explorer als einzelne, eigenständige HTML-Datei – keine Installation, kein Server, keine Internetverbindung nötig. Einfach `index.html` öffnen, oder live unter [mtedaldi.github.io/dewpoint-lab](https://mtedaldi.github.io/dewpoint-lab/).

## Funktionsumfang

- Sechs physikalische Grössen als gleichberechtigte, gegenseitig verknüpfte Variablen: Temperatur, relative Feuchte, Taupunkt, Dampfdruck, absolute Feuchte, Wet-Bulb-Temperatur
- Lock-/Last-Input-Logik: eine Variable ist fixiert, die zuletzt manuell geänderte ist die zweite unabhängige Grösse – alle übrigen werden live nachgerechnet
- Physikalisch konsistente Berechnung (Magnus-Näherung für Sättigungsdampfdruck, numerische Bestimmung der Wet-Bulb-Temperatur über die psychrometrische Gleichung)
- Detailwerte: Sättigungsdampfdruck, Dampfdruckdefizit (VPD)
- Taupunkt-Bewertung mit leicht humorvoller Einordnung ("Jammern erlaubt")
- Kondensationsrisiko-Check anhand einer Oberflächentemperatur
- Explorer-Slider für beliebige Parameter
- Diagramm: Taupunkt vs. relative Feuchte bei aktueller Temperatur (reines Canvas, keine Bibliothek)
- Mehrsprachig: Deutsch, Französisch, Italienisch, Englisch, inkl. automatischer Spracherkennung
- Einheiten frei wählbar (Temperatur: °C/°F/K/°R, Druck: Pa/hPa/kPa/bar/mbar/mmHg/Torr/psi, absolute Feuchte: g/m³/kg/m³) plus Presets (Metrisch/SI/Imperial)
- Dark Mode (automatisch nach Systemeinstellung, manuell umschaltbar)
- Speicherung des letzten Zustands in `localStorage`, funktioniert aber auch ohne
- Zustand teilbar über URL-Parameter (`?T=20&RH=60`) und Web Share API
- Grundlegende Tastaturbedienung und Screenreader-Labels

**Nicht enthalten in dieser Version (v1):** das zweite, optionale psychrometrische Übersichtsdiagramm (Abschnitt 13.2 der Spezifikation) – bewusst auf Wunsch weggelassen, kann später ergänzt werden, ohne die Berechnungslogik anzufassen.

## Physikalische Grundlagen

- Sättigungsdampfdruck: Magnus-Tetens-Näherung (getrennte Formeln für Wasser/Eis), Gültigkeitsbereich ca. −65 bis +60 °C
- Wet-Bulb-Temperatur: numerische Lösung der psychrometrischen Gleichung (belüftetes Psychrometer, Standardluftdruck 1013,25 hPa) via Bisektion – kein grobes Faustformel-Verfahren
- Alle sechs Grössen werden aus dem kanonischen Zustandspaar (Temperatur, tatsächlicher Dampfdruck) abgeleitet; bei nicht-trivialen Variablenkombinationen (z. B. relative Feuchte + Wet-Bulb) wird die Temperatur numerisch bestimmt

Die Kernformeln wurden isoliert gegen die in der Spezifikation genannten Referenzwerte getestet (u. a. 20 °C/50 % rF → Taupunkt ≈ 9,3 °C; 100 % rF → Taupunkt = Wet-Bulb = Lufttemperatur).

## Transparenzhinweis zur Entstehung

Diese Anwendung wurde grösstenteils mit Unterstützung von Claude (Anthropic) auf Basis einer detaillierten technischen Spezifikation erstellt. Die Kernberechnungen (Sättigungsdampfdruck, Lock-Solver, Wet-Bulb-Lösung) wurden isoliert getestet; ein vollständiges manuelles Review – insbesondere von Kantenfällen, Barrierefreiheit und Übersetzungen – wurde bislang nicht durchgeführt. Rückmeldungen und Korrekturen sind willkommen.

## Lizenz

Keine Angabe / nach Wunsch des Repo-Inhabers zu ergänzen.
