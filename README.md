# LernApp

Desktop learning app for the German Abitur (Schleswig-Holstein Fachanforderungen).  
Written in Blood. Fully offline — no browser, no server.

**UI language:** English (all navigation, tabs, buttons, status messages and other interface labels).  
**Learning content:** German by default, including generated maths practice questions and solutions. English subject content is in English, and language subjects include target-language examples where appropriate.

## Curriculum and exam references

- `CURRICULUM_AUDIT.md` maps the 12 relevant subjects against the current Schleswig-Holstein framework and identifies remaining work.
- `CURRICULUM_OVERVIEW.md` lists the available themes.
- `ABITUR_MOCK_EXAMS.md` contains original practice papers; `MATHEMATIK_ABITUR_KLAUSUREN.md` contains two additional two-part Mathematics papers; `ABITUR_RESOURCES.md` links to official past papers and annual examination rules.
- `PHYSIK_CURRICULUM_CROSSWALK.md` maps the official Schleswig-Holstein Sek-II Physics requirements to the app's themes and identifies remaining competency gaps.

## Features

- Structured notes per theme (`content.md`)
- Flashcards with progress tracking
- Multiple-choice quizzes (up to 10 random questions per round)
- Matching exercises
- Practice tab for Mathematik (generated tasks and worked solutions are in German; the tab and controls remain in English)
- Individual unfinished themes can be marked "(incomplete)" when content is not ready
- Subject relevance checkboxes, bulk Add all / Remove all actions, and a collapsible Irrelevant subjects section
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
Learned flashcards are stored in `progress.txt`. Subject visibility preferences are stored locally in `config.json`; the file is git-ignored and created when preferences change. A fresh clone starts with every subject in the main list. `config.example.json` documents the empty default structure.

## Subjects currently available

| Subject | Themes | Interactive content |
|---|---:|---|
| Mathematik | 8 | all 8 + Practice tab |
| Chemie | 7 | all 7 |
| Geschichte | 7 | all 7 |
| Biologie | 6 | all 6 |
| Physik | 11 | all 11 |
| Informatik | 5 | all 5 |
| Englisch | 3 | all 3 |
| Sport | 3 | all 3 |
| Theater | 3 | all 3 |
| Philosophie | 3 | all 3 |
| Wirtschaft / Politik | 3 | all 3 |
| Deutsch | 3 | all 3 |
| Chinesisch | 2 | both foundation themes |
| Dänisch | 2 | both foundation themes |
| Evangelische Religion | 2 | both foundation themes |
| Französisch | 2 | both foundation themes |
| Geographie | 2 | both foundation themes |
| Griechisch | 2 | both foundation themes |
| Katholische Religion | 2 | both foundation themes |
| Kunst | 2 | both foundation themes |
| Latein | 2 | both foundation themes |
| Musik | 2 | both foundation themes |
| Russisch | 2 | both foundation themes |
| Spanisch | 2 | both foundation themes |

**Total: 24 subjects · 86 themes · 0 themes currently marked incomplete.** All 86 themes have notes, flashcards, quizzes and matching exercises; Mathematik also has a generated Practice tab.

### Newly added foundation themes

The 12 subjects that were previously outline-only now each have two interactive foundation themes:
- **Chinesisch:** Schrift, Aussprache and grammar; communication and culture.
- **Dänisch:** language system and grammar; communication and Danish / cross-border culture.
- **Evangelische Religion:** Bible, God and theology; ethics, church and religious diversity.
- **Französisch:** grammar and communication; texts and the Francophone world.
- **Geographie:** physical geography and climate; human geography, globalisation and sustainability.
- **Griechisch:** Ancient Greek forms and translation; literature, philosophy and antiquity.
- **Katholische Religion:** Bible, Christology and church; ethics and Catholic social teaching.
- **Kunst:** visual language and artwork analysis; art history and creative process.
- **Latein:** morphology, syntax and translation; Roman literature and culture.
- **Musik:** music theory and listening analysis; music history, media and practice.
- **Russisch:** Cyrillic script and grammar; text work and cultural perspectives.
- **Spanisch:** grammar and communication; texts and cultural diversity.

These are substantive starting modules, not a claim that every possible course topic has been exhaustively covered or checked line by line against every current syllabus. See `CURRICULUM_OVERVIEW.md` for scope and `WORKING_ON.md` for remaining work.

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

The original 62 themes have been deepened, and 24 interactive foundation themes have been added across 12 previously incomplete subjects:

- **Deutsch:** grammar and syntax, communication models, register and language change, material-based writing and literary comparison.
- **Philosophie:** anthropology and conceptions of human nature, responsibility and care ethics, epistemology and scientific reasoning.
- **Wirtschaft / Politik:** EU institutions and subsidiarity, international relations, globalisation, social security, inequality and climate-policy trade-offs.
- **Englisch:** literary periods and comparison, mediation workflows, exam writing models and more precise grammar.
- **Sport:** biomechanics, movement analysis, tactics, Fair Play, sport and society, and training-plan evaluation.
- **Theater:** practical Stanislavski and Brecht exercises, contrasting staging concepts and production analysis.
- **Informatik:** cryptography, digital signatures, certificates and complexity.
- **Biologie:** synaptic plasticity, LTP experiment evaluation and native vector diagrams for neurons, action potentials, synapses and chloroplasts.
- **Mathematik, Physik, Chemie and Geschichte:** graph and force schematics, equilibrium/energy diagrams, worked examples and source-analysis practice.

### Abitur practice and scope limitations

- `ABITUR_MOCK_EXAMS.md` contains 12 original subject-specific mock examination packs for the established core subjects. Each uses fictional practice materials, multi-part tasks, point allocations and suggested study time. They are practice papers, not official examination papers or a guarantee of official timing.
- All 62 original theme notes have been checked for explicit **[gA]** / **[eA]** learning orientation. All 24 new foundation themes also include level guidance. These are editorial study aids, not an official IQSH classification of every individual topic.
- New subject modules provide a foundation. The exact course, proficiency path, required works and local syllabus still need to be checked with the school.
- The content renderer supports offline vector diagrams through the UI library's canvas API. Four initial Biology figures are implemented; Mathematics, Physics and Chemistry still need subject-specific diagrams.

The content renderer supports offline vector diagrams. Initial Biology figures are implemented; diagram coverage across Mathematics, Physics and Chemistry remains open. The 12 newly completed subjects have two interactive foundation themes each; further course-specific depth and a line-by-line standards audit remain open.

## Not carried over from the earlier Python/Streamlit version

- AI content generation (Ollama)

## What is next

See `WORKING_ON.md`.

## Contributing

PRs and issues are welcome — especially deeper notes, additional themes, and full exam-style tasks.
