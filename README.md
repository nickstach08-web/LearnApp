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
- Unfinished subjects are marked "(incomplete)"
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
| Geschichte           | 7      | all 7                                                   |
| Biologie             | 6      | all 6                                                   |
| Physik               | 11     | all 11                                                  |
| Informatik           | 5      | all 5                                                   |
| Englisch             | 3      | all 3                                                   |
| Sport                | 3      | all 3                                                   |
| Theater              | 3      | all 3                                                   |
| Philosophie          | 3      | all 3                                                   |
| Wirtschaft / Politik | 3      | all 3                                                   |
| Deutsch              | 3      | all 3                                                   |

**Total: 12 subjects with 62 themes, plus 12 subjects that are listed but incomplete.**

### Incomplete (outline only, no cards or quiz yet)
Chinesisch, Dänisch, Evangelische Religion, Französisch, Geographie, Griechisch, Katholische Religion, Kunst, Latein, Musik, Russisch, Spanisch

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
- Humanbiologie und Neurobiologie (including synaptic plasticity, learning, memory and behaviour)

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
- Schwingungen
- Bewegungen in Feldern
- Elektrizität und Magnetismus
- Optik und Wellen
- Quantenphysik
- Atom- und Kernphysik
- Thermodynamik *(optional topic)*
- Relativitätstheorie *(optional topic)*
- Astrophysik *(optional topic)*
- Elementarteilchen und Festkörper *(optional topic)*

### Informatik themes
- Algorithmen und Datenstrukturen
- Programmierung
- Datenbanken
- Netze und Internet
- Theoretische Informatik

### Englisch themes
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
- Wichtige Denker (expanded political philosophy: Hobbes, Locke, Rousseau, Rawls and Habermas)

### Wirtschaft / Politik themes
- Demokratie und Politiksystem
- Wirtschaftsordnung und Märkte
- Wirtschaftspolitik und Nachhaltigkeit

### Deutsch themes
- Literatur-Epochen
- Textanalyse-Methoden
- Wichtige Werke und Deutungen


## Recent curriculum expansions

The existing 62 themes have been deepened without changing the theme count:

- **Deutsch:** grammar and syntax, communication models, register and language change, material-based writing and literary comparison.
- **Philosophie:** anthropology and conceptions of human nature, responsibility and care ethics, epistemology and scientific reasoning.
- **Wirtschaft / Politik:** EU institutions and subsidiarity, international relations, globalisation, social security, inequality and climate-policy trade-offs.
- **Englisch:** literary periods and comparison, mediation workflows, exam writing models and more precise grammar.
- **Sport:** biomechanics, movement analysis, tactics, Fair Play, sport and society, and training-plan evaluation.
- **Theater:** practical Stanislavski and Brecht exercises, contrasting staging concepts and production analysis.
- **Informatik:** cryptography, digital signatures, certificates and complexity.
- **Biologie:** synaptic plasticity, LTP experiment evaluation and text-based diagrams.
- **Mathematik, Physik, Chemie and Geschichte:** graph and force schematics, equilibrium/energy diagrams, worked examples and source-analysis practice.

### Practice and scope limitations

Newer sections include multi-part practice tasks, point allocations, expected results or assessment criteria, and explicit **[gA]** / **[eA]** orientation where appropriate. These are topic-level practice sets, **not complete timed Abitur examinations**. Existing material has not yet been audited line by line for gA/eA differentiation.

The app's current content renderer is text-based. Diagrams added in this update are readable text schematics, not embedded graphical illustrations. The 12 subjects listed as incomplete below remain outline-only; they have not been presented as finished courses.

## Not carried over from the earlier Python/Streamlit version

- AI content generation (Ollama)

## What is next

See `WORKING_ON.md`.

## Contributing

PRs and issues are welcome — especially deeper notes, additional themes, and full exam-style tasks.
