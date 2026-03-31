# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projekt-Übersicht

Interaktive Webseite für einen Eishockey-Offseason-Trainingsplan (persönliches Hobbyprojekt). Zielgruppe: 45 Jahre, 96 kg, Fokus auf Schnelligkeit und Sprungkraft auf dem Eis, mit Reha nach Fibulafraktur.

## Entwicklung

Keine Build-Pipeline – das Projekt besteht aus einer einzelnen statischen HTML-Datei. Lokale Vorschau:

```bash
python3 -m http.server 8000
```

Dann im Browser: `http://localhost:8000/trainingsplan.html`

## Architektur

**`trainingsplan.html`** – Einzige Quelldatei, enthält HTML/CSS/JS in einem Dokument:

- **Navigation**: Tab-basierte Wochentagsansicht (Montag–Sonntag) mit Smooth Scroll
- **Übungskarten**: Aufklappbare Cards mit Details, Tipps und YouTube-Links
- **Intervall-Visualizer**: Grafische Darstellung von Arbeits-/Pausenintervallen für Rolltrainer-Einheiten
- **Gewichtstracking**: LocalStorage-basiertes System für 7 Kraftübungen (Goblet Squat, Bulgarian Split Squat, Duck Walk, RDL, KB Swing, Farmers Carry, Bent Row) – bis zu 10 Einträge pro Übung, datumgestempelt

**`Offseason Trainingsplan – Hobby Eishockey.md`** – Die inhaltliche Grundlage (Trainingsplan in Prosa/Markdown), aus der die HTML-Seite erstellt wurde.

## Deployment

Die Seite ist auf **GitHub Pages** veröffentlicht:

- **URL**: https://kaffeekraft.github.io/hockey-offseason/trainingsplan.html
- **Repository**: https://github.com/kaffeekraft/hockey-offseason
- **Branch**: `master`, Root-Verzeichnis (`/`)

Änderungen werden nach einem `git push` automatisch von GitHub Pages neu gebaut (ca. 1-2 Minuten).

```bash
git add trainingsplan.html
git commit -m "Beschreibung der Änderung"
git push
```

## Technische Details

- Vanilla HTML/CSS/JavaScript, keine Frameworks oder Dependencies
- CSS Custom Properties (`--color-*`, `--spacing-*`) für das Theme
- Farbschema: Blau, Orange, Grün, Lila als Hauptfarben
- Mobile-first, responsive mit sticky Navigation
- Gesamte State-Verwaltung via `localStorage`
