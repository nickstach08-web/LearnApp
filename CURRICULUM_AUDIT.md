# Curriculum audit – Schleswig-Holstein Abitur

**Scope:** the user's 12 relevant subjects only. Personal visibility exclusions (Chinesisch, Daenisch, Evangelische_Religion, Franzoesisch, Geographie, Griechisch, Katholische_Religion, Kunst, Latein, Musik, Russisch, Spanisch) remain in the application but are outside this audit.

**Audit date:** 2027-01-02  
**Target:** complete preparation through the second year of the Qualifikationsphase (Q2), with useful extensions beyond Q2 where appropriate.  
**Important:** this is a repository-to-curriculum audit, not a certification that every school-specific course sequence or every individual learning statement is covered. The Fachanforderungen set a binding framework; the school's schulinternes Fachcurriculum and the current subject-specific Abitur regulations determine the concrete selection and examination details.

## 1. Repository inventory

- Relevant subjects: 12
- Relevant theme notes found: 62
- Themes missing one or more expected interactive files: 0
- Expected files per theme: `content.md`, `flashcards.json`, `quiz.json`, `matching.json`

All relevant theme folders have the four expected content and exercise files.

This inventory checks file presence, not the correctness or depth of every exercise.

## 2. Which official documents apply?

The IQSH Fachportal is the authoritative document index. The general part of the Fachanforderungen applies from school year 2024/25. Subject-specific versions differ; a newer Sek-I revision does not automatically replace the Sek-II section.

| Subject | Current Sek-II reference shown by IQSH | Audit note |
|---|---|---|
| Mathematik | Fachanforderungen Sekundarstufe, 2. überarbeitete Auflage (2024) | Current and detailed E/Q-phase progression |
| Biologie | Fachanforderungen Biologie (2023); Sek-II part carried unchanged into 2026 edition | Use 2023/2026 document's Sek-II section |
| Chemie | Fachanforderungen Chemie (2022); Sek-II part carried unchanged into 2026 edition | Use 2022/2026 document's Sek-II section |
| Physik | Fachanforderungen Physik (2022); Sek-II part carried unchanged into 2026 edition | Use 2022/2026 document's Sek-II section |
| Deutsch | Fachanforderungen Deutsch Sekundarstufe (2024) | Revised version applies from 2024/25 progressively |
| Englisch | Fachanforderungen Sekundarstufe (2014), plus current central examination topic and annual rules | 2026 revision is an Anhörungsfassung, not yet binding |
| Geschichte | Fachanforderungen Geschichte Sekundarstufe (2016) | Use current subject document and annual examination rules |
| Informatik | Fachanforderungen Informatik Sekundarstufe (2021) | Use current subject document and Leitfaden 2023 |
| Philosophie | Fachanforderungen Philosophie Sekundarstufe (2016) | Use current subject document and Leitfaden 2018 |
| Sport | Fachanforderungen Sport Sekundarstufe (2015) | Practical and theoretical dimensions both matter |
| Theater / Darstellendes Spiel | Fachanforderungen Darstellendes Spiel Sekundarstufe (2019) | Practical project and reflection work are essential |
| Wirtschaft / Politik | Fachanforderungen Wirtschaft/Politik Sekundarstufe (2016) | The 2026 draft concerns Sek I; do not treat it as the binding Sek-II curriculum |

The historical Sek-II Lehrpläne from 2002 are listed separately by IQSH as historical documents. They must not be used as the current binding reference when a newer Fachanforderung exists.

## 3. Mathematics – phase-by-phase check against the 2024 Fachanforderungen

The 2024 Fachanforderungen explicitly show an introductory year, the first Qualifikationsphase year and the second Qualifikationsphase year. The school may shift the order of Q-phase strands.

| Phase | Official content | Existing app location | Status |
|---|---|---|---|
| E | Differential calculus, extrema, inflection points | Funktionen und Analysis | Covered; graphical interpretation needs a more explicit exercise |
| E | Vectors in R²/R³, lines, line positions | Analytische Geometrie und Vektoren | Covered |
| E | Basic probability and conditional probability | Stochastik und Wahrscheinlichkeit | Covered |
| Q1 | Integral calculus and e-function | Funktionen und Analysis | Covered |
| Q1 | Deeper differential/integral calculus | Funktionen und Analysis | Covered, but graph-based derivative/antiderivative interpretation needs expansion |
| Q1 | Scalar product, planes, vector product, positions, distances | Analytische Geometrie und Vektoren | Covered |
| Q1 | Random variables, expectation, spread, binomial, hypergeometric and normal distributions | Stochastik und Wahrscheinlichkeit | Covered |
| Q2 | Function families | Funktionen und Analysis | Covered |
| Q2 | Further differential/integral calculus | Funktionen und Analysis | Covered; add explicit graphical differentiation and sketching antiderivatives |
| Q2 | Further analytic geometry | Analytische Geometrie und Vektoren | Covered; circles and spheres are useful extensions in the notes |
| Q2 | Significance tests | Stochastik und Wahrscheinlichkeit | Covered; one-sided decisions and interpretation should be practised more explicitly |
| Q2 | Estimating probabilities | Stochastik und Wahrscheinlichkeit | Partially covered by confidence intervals; add assumptions and interpretation |

### Mathematics details to strengthen

- **Add explicit graph-to-derivative work:** infer the sign and approximate value of f' from a graph, then sketch f' from f and vice versa.
- **Add sketching antiderivatives:** use the sign of f to determine where an antiderivative F rises/falls; identify stationary points of F where f crosses zero; explain the additive-constant ambiguity.
- **Add piecewise/composite functions:** continuity and differentiability at joining points, using one-sided limits and one-sided slopes.
- **Strengthen probability estimation:** interpret sample proportions and confidence intervals, state assumptions, and explain why a confidence interval is not a guarantee about one particular sample.
- **Strengthen significance-test practice:** formulate H0/H1 in context, choose the correct tail, determine a rejection region, interpret alpha and both error types, and write a decision in context.

Already present and therefore **not** to be marked missing: the current analysis notes include mean-value integrals and the x-axis rotation-volume formula. The 2024 Fachanforderungen explicitly allow rotation about the x-axis; this is already represented.

### Mathematics extensions beyond the standard progression

Complex numbers and the advanced matrix topics are explicitly labelled as extensions. Keep them available, but visually separate them from required E/Q1/Q2 material so they do not obscure exam priorities.

## 4. Subject-by-subject audit

Status meanings:
- **Broad match:** the repository has dedicated notes and exercises for the main subject areas visible in the official framework.
- **Partial:** the main topic areas are represented, but a meaningful competency, practical component, course-specific requirement or examination corridor is not yet demonstrated systematically.
- **Course-dependent:** the exact selection cannot be settled without the user's school's course plan, teacher instructions or current annual examination rules.

| Subject | Existing repository coverage | Audit result | Work still needed |
|---|---|---|---|
| Biologie | Cell biology; genetics and molecular biology; evolution; ecology; metabolism and energy; human/neurobiology. Includes PCR/gel electrophoresis, enzyme data, eutrophication, LTP and evolutionary data. | **Broad match / partial competencies** | Expand experimental planning, control variables, data/statistical interpretation, evaluation of limitations and linking molecular/cellular to organism/ecosystem levels. Check the full Sek-II content corridor against the 2023 Fachanforderungen and current annual rules. |
| Chemie | Matter/particles/atomic structure; bonding; stoichiometry; acids/bases/salts; organic chemistry; redox/electrochemistry; equilibrium/kinetics/energetics. | **Broad match / partial competencies** | Add more complete material-based laboratory tasks: planning, safety/context, observation vs. interpretation, measurement uncertainty, reaction-mechanism reasoning, equilibrium calculations and evaluation of models. Verify all required organic reaction pathways and energetic concepts against the 2022 Sek-II section. |
| Deutsch | Literary periods; text-analysis methods; selected works and interpretation; writing, argumentation and material-based tasks. | **Partial / course-dependent** | Do not treat the work list as mandatory. Add more practice for the current task formats/operators, language reflection, communication/media texts, comparison and material-based writing. Required works and thematic corridors must be matched to the actual course and annual rules. |
| Englisch | Grammar; literature/culture; text types and analysis; mediation and writing. UK topic context is documented. | **Partial / course-dependent** | Expand listening/viewing and speaking tasks, register and audience choices, mediation under time pressure, comparative analysis and argumentation. The exact reading list is school/course-dependent. Keep the 2026 revised Fachanforderungen marked as a draft until formally adopted. |
| Geschichte | Antiquity to contemporary history; Enlightenment/revolution; industrialisation/nationalism; Weimar/National Socialism; Cold War/division; human and women's rights. Source criticism and historical judgement are present in selected modules. | **Partial** | Expand systematic source genres, author/audience/context, continuity/change, multi-causal explanation, perspective comparison, historical controversy and evidence-based judgement. The current theme sequence is a broad survey, not proof that each school's Q-phase thematic sequence is covered. |
| Informatik | Algorithms/data structures; programming; databases; networks/internet; theoretical computer science. | **Broad match / partial competencies** | Strengthen full problem-solving cycles: requirements, modelling, algorithm design, implementation, testing, debugging, documentation and evaluation. Include database modelling/queries and network/security cases as material-based tasks. Verify the 2021 Fachanforderungen and 2023 Leitfaden in detail. |
| Mathematik | Eight themes, including analysis, analytic geometry, stochastics, algebra and geometry; generated practice. | **Broad match; targeted additions required** | Implement the five strengthening points in section 3 and keep above-curriculum extensions clearly labelled. |
| Philosophie | Epistemology; ethics; thinkers, including political philosophy, justice and anthropology. | **Broad topic match / partial methods** | Add more primary philosophical text extracts (where copyright permits), structured argument reconstruction, premise/conclusion analysis, objections, counterexamples and justified judgement. Check the course's chosen problem areas and authors. |
| Physik | Mechanics; oscillations; motion in fields; electricity/magnetism; optics/waves; quantum; atomic/nuclear physics. Thermodynamics, relativity, astrophysics and particle/solid-state physics are labelled extensions. | **Broad match / partial competencies** | Add more experimental design, uncertainty/error analysis, graph linearisation, model assumptions, derivations and data interpretation. Confirm which optional/advanced modules are actually part of the user's course. |
| Sport | Sport biology, psychology and training theory; biomechanics, tactics, fair play and social context. | **Partial** | Theory notes cannot replace practical performance. Add movement-observation protocols, technique/tactics analysis, training-plan evaluation and reflection on practical performance. The actual sport activity areas and practical examination requirements must come from the school course. |
| Theater / Darstellendes Spiel | Acting foundations; staging and analysis; theatre history; production case study and practical exercises. | **Partial** | Add a repeatable production portfolio: concept, rehearsal log, role/team contribution, performance documentation, audience response and post-performance reflection. Practical performance cannot be completed by reading notes alone. |
| Wirtschaft / Politik | Democracy and political system; economic order and markets; economic policy and sustainability; EU, globalisation, welfare and justice. | **Broad topic match / partial competencies** | Add more data-based economic analysis, policy instruments and trade-offs, stakeholder perspectives, market failure/externalities, labour-market and distributional analysis, and evidence-based political/economic judgement. Match the precise Q-phase focus to the school course and annual examination rules. |

## 5. Cross-subject competencies

The general part of the Fachanforderungen and the subject documents expect more than recall of definitions. Across the app, the following should be trained explicitly:

| Competency | Current app evidence | Target |
|---|---|---|
| Explain concepts accurately | Notes and flashcards across all themes | Keep |
| Apply knowledge to unfamiliar material | Some integrated mock tasks and subject tasks | Expand in every relevant subject |
| Analyse data, graphs, diagrams and sources | Present in Mathematics, Biology, Chemistry, Physics and History | Add more subject-specific datasets and source packs |
| Plan and evaluate investigations | Examples exist in Biology and Chemistry; uneven elsewhere | Expand, especially in science subjects |
| Build arguments and evaluate alternatives | Present in German, English, Philosophy and WiPo | Add operator-based marking criteria |
| Use subject-specific methods and terminology | Present, but uneven | Add checklists and worked examples |
| Practical performance and reflection | Sport and Theater include theory/practice prompts | Must be tied to real class activities and teacher/course criteria |
| Oral, presentation and discussion tasks | Some mock-exam prompts | Add structured speaking/presentation tasks across subjects |

## 6. Official Abitur examinations and regulations

The app currently contains **12 original mock-exam packs** in `ABITUR_MOCK_EXAMS.md`. These are self-created practice tasks, not official past papers.

Official Schleswig-Holstein resources:
- **Official central examination tasks:** the state provides the last five years (currently 2022–2026) for centrally examined subjects including German, Mathematics, English, Biology, Chemistry and Physics. Some source materials are removed from the downloadable documents for copyright reasons; use the source references to locate the original material where lawfully available.
- **Subject-specific examination regulations:** the state lists the latest three years (currently 2027–2029). These are particularly important for exam formats, permitted aids and subject-specific requirements.
- **General central Abitur information:** central examination framework and applicable regulations.

Do not copy copyrighted official source material into this repository. Add official links and original parallel practice tasks instead. For each exam year, check the exact applicable regulations; do not assume that a 100-point practice pack or suggested time reproduces the official exam.

## 7. Official source index

- IQSH, current Fachanforderungen and Leitfäden: https://fachportal.lernnetz.de/sh/fachanforderungen.html
- Mathematics 2024, Sek I/II: https://fachportal.lernnetz.de/sh/fachanforderungen/mathematik.html
- Biology: https://fachportal.lernnetz.de/sh/fachanforderungen/biologie.html
- Chemistry: https://fachportal.lernnetz.de/sh/fachanforderungen/chemie.html
- German: https://fachportal.lernnetz.de/sh/fachanforderungen/deutsch.html
- English: https://fachportal.lernnetz.de/sh/fachanforderungen/englisch.html
- History: https://fachportal.lernnetz.de/sh/fachanforderungen/geschichte.html
- Informatics: https://fachportal.lernnetz.de/sh/fachanforderungen/informatik.html
- Philosophy: https://fachportal.lernnetz.de/sh/fachanforderungen/philosophie.html
- Physics: https://fachportal.lernnetz.de/sh/fachanforderungen/physik.html
- Sport: https://fachportal.lernnetz.de/sh/fachanforderungen/sport.html
- Theater / Darstellendes Spiel: https://fachportal.lernnetz.de/sh/fachanforderungen/darstellendes-spiel.html
- Economics / Politics: https://fachportal.lernnetz.de/sh/fachanforderungen/wirtschaft-politik.html
- Central Abitur information: https://www.schleswig-holstein.de/DE/landesregierung/themen/bildung-hochschulen/zentrale-abschluesse/allg-zentralabitur
- Official past examination tasks (last five years): https://www.schleswig-holstein.de/DE/landesregierung/themen/bildung-hochschulen/zentrale-abschluesse/allg-zentralabitur/Zentralabitur_Pruefungsaufgangen
- Subject-specific examination regulations (last three years): https://www.schleswig-holstein.de/DE/landesregierung/themen/bildung-hochschulen/zentrale-abschluesse/allg-zentralabitur/Zentralabitur_fachspez_Pruefungsregelungen

## 8. Next development order

1. Complete Mathematics' explicit graphical and piecewise-function gaps and strengthen Q2 probability estimation/significance-test tasks.
2. Expand Biology, Chemistry and Physics experimental/data-analysis tasks.
3. Expand German and English operator, material-based writing, listening/speaking and course-specific practice.
4. Expand History, Philosophy and WiPo source/text/data-based judgement tasks.
5. Add Informatics project-cycle exercises.
6. Add Sport and Theater practical portfolio/reflection templates.
7. For every subject, create a mapping from each official competency to exact app section(s), with a source page/section and a test task. Only then mark the subject as fully audited.

**Current conclusion:** the app has broad topic coverage through Q2 in several major subjects, but it is not yet defensible to claim that all 12 subjects are fully curriculum-complete. The matrix above identifies what is already represented and what must still be developed or verified.
