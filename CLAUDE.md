# Latein Nachhilfe – Arbeitsbereich

## Projektübersicht

Dieser Ordner enthält alle Materialien für die Lateinnachhilfe: LaTeX-Vorlagen, fertige
Arbeitsblätter sortiert nach Lehrjahr und eine Bildbibliothek für römische Illustrationen.

## Ordnerstruktur

```
latein_nachhilfe/
├── CLAUDE.md                 ← diese Datei
├── templates/
│   └── arbeitsblatt.tex      ← Mastervorlage für alle neuen Blätter
├── assets/
│   └── images/
│       └── QUELLEN.md        ← empfohlene Bildquellen (Public Domain)
├── alte_blätter/             ← Vorhandene Blätter – NICHT ANFASSEN
│   ├── Die Unterwelt - Relativsätze.pdf
│   └── fomatinspiration.sty  ← Stil-Referenz
├── lehrjahr-1/               ← Fertige Blätter 1. Lehrjahr
├── lehrjahr-2/               ← Fertige Blätter 2. Lehrjahr
└── output/                   ← Kompilierte PDFs
```

## Neue Arbeitsblätter erstellen

1. `templates/arbeitsblatt.tex` kopieren, z. B. nach `lehrjahr-1/kng_kongruenz.tex`
2. Die vier Variablen im Preamble anpassen:
   ```latex
   \renewcommand{\Thema}{Dein Thema}
   \renewcommand{\Lehrjahr}{1.~Lehrjahr}
   \renewcommand{\Lektion}{PONTES Lektion~5}
   \renewcommand{\Datum}{27. April 2026}
   ```
3. Inhalt zwischen `\begin{document}` und `\end{document}` ersetzen
4. Kompilieren (zweimal für korrekte Kopfzeilen):
   ```
   pdflatex -output-directory=../output/ mein_blatt.tex
   pdflatex -output-directory=../output/ mein_blatt.tex
   ```

## Verfügbare LaTeX-Environments

| Environment | Verwendung |
|---|---|
| `\begin{lattext}[Titel]` | Lateinischer Lesetext in Terrakotta-Rahmen |
| `\begin{vokabeln}` | Zweispaltige Vokabelliste (Latein / Deutsch) |
| `\begin{grammatikbox}[Titel]` | Grammatikregel in blauem Kasten |

## Verfügbare Befehle

| Befehl | Beschreibung |
|---|---|
| `\aufgabe{Text}` | Nummerierte Aufgabe (Zähler läuft durch) |
| `\aufgabeStern{Text}` | Aufgabe mit Stern (★, für Schwierigeres) |
| `\linie` | Einzelne horizontale Linie |
| `\linien{n}` | n Linien für Schülerantworten |
| `\konjugationstabelle` | Leere 3×2-Konjugationstabelle zum Ausfüllen |
| `\merke{Text}` | Gelber Merke!-Kasten |
| `\bild{Datei}{Unterschrift}` | Bild aus assets/images/ einfügen |

## Design-Referenz

- **Schrift**: FiraSans (serifenlos), aus `fomatinspiration.sty`
- **Seitenränder**: links/rechts 2 cm, oben 2,5 cm, unten 2 cm
- **Farbpalette** (mediterran):
  - `latinrot` – Terrakotta (180, 60, 40): Aufgaben, Rahmen Lesetext
  - `latinocker` – Ocker (200, 155, 65): Vokabel-Rahmen, Merke-Kasten
  - `latinblau` – Mediterranblau (50, 90, 140): Grammatikboxen
  - `latinhell` – Cremeweiß (252, 247, 238): Box-Hintergrund
- **Kopfzeile**: links Thema (rot/fett), Mitte „Latein – Lektion" (fett), rechts Lehrjahr + Datum

## Didaktische Referenz

`alte_blätter/Die Unterwelt - Relativsätze.pdf` – Musterarbeitsblatt mit bewährter
Aufgabenstruktur: Lesetext → Vokabeln → Grammatikbox → Übungsaufgaben.

## Lehrplan-Eckdaten (PONTES)

| Lehrjahr | Lektionen | Schwerpunkte |
|---|---|---|
| 1 | 1–10 | Präsens, Kasus (Nom/Akk/Gen/Dat/Abl), KNG-Kongruenz, esse |
| 2 | 11–20 | Imperfekt, Perfekt, Partizipien, Passiv, Gerundium |
