# Working on

Status is kept conservative:
- [x] Implemented in the repository and checked structurally.
- [~] A useful foundation or partial solution exists; a clearly stated dependency or further depth remains.
- [ ] Not completed.

## Completed in this pass

- [x] **All 12 previously incomplete subjects** now have two interactive foundation themes each: Chinesisch, Dänisch, Evangelische Religion, Französisch, Geographie, Griechisch, Katholische Religion, Kunst, Latein, Musik, Russisch and Spanisch.
- [x] Added notes, flashcards, quiz questions and matching exercises to all 24 new themes.
- [x] Removed all 12 old `incomplete.txt` markers after the new modules were in place.
- [x] Added **12 subject-specific Abitur mock-exam packs** for Deutsch, Mathematik, Englisch, Biologie, Chemie, Physik, Geschichte, Informatik, Philosophie, Wirtschaft/Politik, Sport and Theater / Darstellendes Spiel.
- [x] Mock papers use original fictional materials, multiple tasks, 100 practice points per subject, assessment criteria and suggested study time.
- [x] Added editorial **[gA] / [eA]** learning guidance to all 62 original theme notes. This is a study aid, not official IQSH mapping or proof of level-specific completeness.
- [x] All 24 foundation themes outside the user's current scope also include [gA] / [eA] learning guidance; these labels are editorial study aids.
- [x] **Biologie:** material-based experimental and data tasks expanded with LTP, PCR / gel electrophoresis, enzyme kinetics, eutrophication and evolutionary allele-frequency examples.
- [x] **Englisch:** the current UK central Abitur topic and the separate consultation draft for revised Fachanforderungen are distinguished in the content.
- [x] **Theater:** documented Berliner Ensemble production case study for *Mutter Courage und ihre Kinder* added, with archival facts separated from direct performance observations.
- [x] README, Curriculum Overview and this roadmap reconciled to the new repository inventory.
- [x] Added per-subject relevance checkboxes, Add all / Remove all controls and a collapsible Irrelevant subjects section. Preferences are stored in a local, git-ignored `config.json`; the tracked example starts empty.

## Repository inventory

- **24 subjects**
- **86 themes**
- **86 themes with notes, flashcards, quiz and matching**
- **0 remaining `incomplete.txt` markers**

The 12 newly added subjects have two foundation themes each. They now have real learning material, but they are not yet as broad as the original 12 subjects and should not be mistaken for exhaustive course coverage.

## Current user scope

The current development/audit priority is the user's 12 relevant subjects: Mathematik, Biologie, Chemie, Deutsch, Englisch, Geschichte, Informatik, Philosophie, Physik, Sport, Theater and Wirtschaft / Politik. The other 12 foundation subjects remain in the repository but are outside this user's requested development scope unless explicitly requested.

## Remaining work

### Curriculum depth and course-specific alignment
- [~] For the 12 in-scope subjects, map every theme line by line to the currently applicable Schleswig-Holstein subject standards and, where available, the actual school course. The gA/eA notes are editorial study guidance, not official IQSH mapping.
- [~] Verify language proficiency paths and exact target-language depth with the actual school course. Some language courses may be new or continued.
- [~] **Englisch:** the UK is the central Abitur topic from 2027 through 2032 according to IQSH. Exact original reading selections and proficiency paths remain course-dependent; the revised 2026 Fachanforderungen are still a consultation draft with planned introduction in 2027/28.
- [~] **Physik:** current theme selection was initially based on a secondary Klett planning summary. A line-by-line check against the official IQSH Fachanforderungen PDF remains open; treat required/optional labels as provisional until then.

### Examination preparation
- [~] The 12 mock-exam packs provide multi-part 100-point practice for the 12 established core subjects. They are original practice material, not official papers, and do not guarantee official duration or permitted aids.
- [ ] Add teacher/course-specific source material, detailed operator rubrics and model solutions where the actual course and permitted materials are known.

### Diagrams and application support
- [~] Text schematics and data tables have been added in Mathematics, Physics, Biology and Chemistry. There are currently no real graphical diagrams; the renderer is text-based.
- [ ] Extend the renderer to display actual vector diagrams or image assets, then replace the text schematics where a true diagram adds value.
- [ ] Run the app and its automated tests after the content changes. JSON structure was checked, but runtime behaviour has not been tested in this pass.

### English and Theatre course-specific material
- [~] English topic corridors are documented, but exact required reading titles must be checked against the individual course.
- [~] Theatre production archive metadata is documented for *Mutter Courage*. A direct viewing-based analysis still requires access to the recording or a production selected by the class.

## Quality notes

- The 72 JSON exercise files created for the 24 new themes were checked for valid JSON and the expected flashcard, quiz and matching structures.
- The original 62 theme notes were individually checked for gA/eA orientation.
- The repository contains 86 theme folders and no remaining incomplete markers.
- No claim is made that every new subject now covers every possible examination topic or that the app has been run successfully.

## Official curriculum references

The current IQSH portal is the authoritative starting point for the relevant Fachanforderungen and course documents:
https://fachportal.lernnetz.de/sh/fachanforderungen.html

For Englisch, distinguish the existing central UK topic (Abitur 2027–2032) from the 2026 consultation draft for revised Fachanforderungen (planned introduction from 2027/28):
https://fachportal.lernnetz.de/index.php/sh/faecher/englisch.html
https://fachportal.lernnetz.de/sh/faecher/englisch/fortbildungen/abiturthema-uk-allgemeine-informationen.html


## Curriculum audit update (2027-01-02)

- [x] Created `CURRICULUM_AUDIT.md` for the user's 12 relevant subjects only; verified 62 theme notes and all four expected files per theme.
- [x] Distinguished current subject-specific Fachanforderungen from historical curricula and draft revisions.
- [x] Mapped Mathematics against the 2024 Fachanforderungen' E/Q1/Q2 progression.
- [x] Expanded Mathematics with piecewise-function continuity/differentiability, graph-based differentiation, sketching antiderivatives, probability estimation and one-sided significance-test practice.
- [x] Added official Schleswig-Holstein links for the last five years of central examination tasks and the latest three years of subject-specific examination regulations in `ABITUR_RESOURCES.md`.
- [~] The other 11 subjects have a first topic-and-competency gap assessment in `CURRICULUM_AUDIT.md`; they are not yet certified line-by-line against every individual standard.
- [~] Practical Sport/Theater performance, course-selected reading lists and school-specific Q-phase sequences require the actual school/course plan and cannot be inferred from the state-wide framework alone.
- [ ] Continue the subject-by-subject expansion: experimental/data tasks in Biology/Chemistry/Physics; material and source analysis in German/English/History/Philosophy/WiPo; project-cycle tasks in Informatics; practical reflection in Sport/Theater.
- [ ] Run `blood test` locally after pulling the commits. No local Blood runtime was available during this repository edit.
