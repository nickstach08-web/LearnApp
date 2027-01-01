# LernApp

Desktop learning app for the German Abitur (Schleswig-Holstein Fachanforderungen).  
Written in Blood. Fully offline — no browser, no server.

**UI language:** English  
**Learning content:** German

## Features

- Structured notes per theme (`content.md`)
- Flashcards with progress tracking
- Multiple-choice quizzes (random rounds)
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

| Subject                | Themes with notes | Full interactive (flashcards + quiz + matching) |
|------------------------|-------------------|-------------------------------------------------|
| Mathematik             | 8                 | all 8 + Practice tab                             |
| Biologie               | 5                 | 1 (Zelle und Zellbiologie)                      |
| Chemie                 | 4                 | –                                               |
| Physik                 | 4                 | –                                               |
| Geschichte             | 6                 | –                                               |
| Informatik             | 2                 | –                                               |
| Philosophie            | 2                 | –                                               |
| Wirtschaft / Politik   | 2                 | –                                               |
| Deutsch                | 1                 | –                                               |

See CURRICULUM_OVERVIEW.md for the detailed mapping to the Fachanforderungen and the list of still-missing themes.

### Mathematik themes
1. Zahlen und Zahlbereiche
2. Terme, Gleichungen, Ungleichungen
3. Funktionen und Analysis
4. Geometrie Ebene und Raum
5. Analytische Geometrie und Vektoren
6. Stochastik und Wahrscheinlichkeit
7. Komplexe Zahlen / Imaginäre Zahlen (beyond curriculum)
8. Lineare Algebra und Matrizen (beyond curriculum)

### Other subjects (current themes)

**Biologie**  
Zelle und Zellbiologie · Genetik und Molekularbiologie · Evolution · Ökologie · Stoffwechsel und Energie

**Chemie**  
Stoffe, Teilchen, Atombau · Chemische Bindung · Reaktionen und Stöchiometrie · Säuren, Basen, Salze

**Physik**  
Mechanik · Elektrizität und Magnetismus · Optik und Wellen · Atom- und Kernphysik

**Geschichte**  
Antike · Mittelalter · Aufklärung & Französische Revolution · Industrialisierung & Nationalismus · Weimarer Republik & Nationalsozialismus · Kalter Krieg & Deutsche Teilung

**Informatik**  
Algorithmen und Datenstrukturen · Programmierung

**Philosophie**  
Erkenntnistheorie · Ethik

**Wirtschaft / Politik**  
Demokratie und Politiksystem · Wirtschaftsordnung und Märkte

**Deutsch**  
Literatur-Epochen

## Not carried over from the earlier Python/Streamlit version

- AI content generation (Ollama)

## Contributing

PRs and issues are welcome — especially deeper notes and interactive sets for the non-math subjects.
