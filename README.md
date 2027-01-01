# LernApp

Desktop learning app for the German Abitur (Schleswig-Holstein Fachanforderungen).  
Written in Blood. Fully offline — no browser, no server.

**UI language:** English  
**Learning content:** German (English subject content is in English)

## Features

- Structured notes per theme (`content.md`)
- Flashcards with progress tracking
- Multiple-choice quizzes (up to 10 random questions per round)
- Matching exercises
- Practice tab for Mathematik (generated tasks)
- LaTeX support for formulas
- Highlighted “remember” boxes

## Quick start

Inside the project folder run:

    blood test
    blood run

Windows needs:
- Clang 16+ with lld-link (LLVM)
- Visual Studio Build Tools with "Desktop development with C++"
- A recent Windows SDK

## Project structure

    data/subjects/<Subject>/<Theme>/
        content.md          # required – the notes
        flashcards.json     # optional
        quiz.json           # optional
        matching.json       # optional

Content format:
- Inline math: \( ... \)
- Display math: \[ ... \] on their own lines
- Lines starting with > become highlighted remember boxes

Restart the app after changing any content files.  
Learned flashcards are stored in progress.txt.

## Subjects currently available

| Subject              | Themes | Full interactive (notes + flashcards + quiz + matching) |
|----------------------|--------|---------------------------------------------------------|
| Mathematik           | 8      | all 8 + Practice tab                                     |
| Chemie               | 7      | all 7                                                   |
| Geschichte           | 7      | 2 complete, 5 with placeholders                         |
| Biologie             | 5      | all 5                                                   |
| Physik               | 4      | all 4                                                   |
| Informatik           | 3      | all 3                                                   |
| English              | 3      | all 3                                                   |
| Sport                | 3      | all 3                                                   |
| Theater              | 3      | all 3                                                   |
| Philosophie          | 3      | all 3                                                   |
| Wirtschaft / Politik | 3      | all 3                                                   |
| Deutsch              | 3      | all 3                                                   |

**Total: 12 subjects, 52 themes.**

Known gap: in Antike, Mittelalter, Aufklärung und Französische Revolution, Industrialisierung und Nationalismus, and Kalter Krieg und Deutsche Teilung, the flashcards, quiz and matching are still placeholders (the notes are there).

See `CURRICULUM_OVERVIEW.md` for the detailed mapping and theme lists.

### Mathematik themes
1. Zahlen und Zahlbereiche
2. Terme, Gleichungen, Ungleichungen
3. Funktionen und Analysis
4. Geometrie Ebene und Raum
5. Analytische Geometrie und Vektoren
6. Stochastik und Wahrscheinlichkeit
7. Komplexe Zahlen / Imaginäre Zahlen (beyond curriculum)
8. Lineare Algebra und Matrizen (beyond curriculum)

### Chemie themes
- Stoffe, Teilchen, Atombau
- Chemische Bindung
- Reaktionen und Stöchiometrie
- Säuren, Basen, Salze
- Organische Chemie
- Redox und Elektrochemie
- Gleichgewicht, Kinetik und Energetik

### Biologie themes
- Zelle und Zellbiologie
- Genetik und Molekularbiologie
- Evolution
- Ökologie
- Stoffwechsel und Energie

### Geschichte themes
- Antike
- Mittelalter
- Aufklärung und Französische Revolution
- Industrialisierung und Nationalismus
- Weimarer Republik und Nationalsozialismus
- Kalter Krieg und Deutsche Teilung
- Menschenrechte und Frauenrechte

### Physik themes
- Mechanik
- Elektrizität und Magnetismus
- Optik und Wellen
- Atom- und Kernphysik

### Informatik themes
- Algorithmen und Datenstrukturen
- Programmierung
- Datenbanken

### English themes
- Grammar and Structures
- Literature and Culture
- Text Types and Analysis

### Sport themes
- Sportbiologie
- Sportpsychologie
- Trainingslehre

### Theater themes
- Grundlagen Schauspiel
- Inszenierung und Analyse
- Theatergeschichte

### Philosophie themes
- Erkenntnistheorie
- Ethik
- Wichtige Denker

### Wirtschaft / Politik themes
- Demokratie und Politiksystem
- Wirtschaftsordnung und Märkte
- Wirtschaftspolitik und Nachhaltigkeit

### Deutsch themes
- Literatur-Epochen
- Textanalyse-Methoden
- Wichtige Werke und Deutungen

## Not carried over from the earlier Python/Streamlit version

- AI content generation (Ollama)

## Contributing

PRs and issues are welcome — especially deeper notes, additional themes, and full exam-style tasks.
