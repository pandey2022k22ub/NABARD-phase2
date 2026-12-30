# Phase II Progress Tracker

**Last updated:** Dec 29, 2026
**Last batch:** P2-B15 (final audit, website 2.1)
**Current stage:** Stage 0, Foundation
**Next batch:** the user decides: a check by a person (O45), or more lessons and MCQs for thin subtopics (O37)
**Blocked by:** Phase I files not supplied (O01)

## 1. Content status

| Type | Target | Drafted | VERIFIED | PARTIAL | UNVERIFIED | DISPUTED | REJECTED |
|---|---|---|---|---|---|---|---|
| MCQ, 1 mark | 70 | 189 | 146 | 43 | 0 | 0 | 0 |
| MCQ, 2 marks | 140 | 321 | 287 | 34 | 0 | 0 | 0 |
| Descriptive, 15 marks | 21 | 33 | 0 | 33 | 0 | 0 | 0 |
| Descriptive, 10 marks | 21 | 42 | 0 | 42 | 0 | 0 | 0 |
| Essay | 7 | 10 | 0 | 10 | 0 | 0 | 0 |
| Precis | 7 | 12 | 0 | 12 | 0 | 0 | 0 |
| Comprehension | 7 | 12 | 0 | 12 | 0 | 0 | 0 |
| Letter | 7 | 15 | 0 | 15 | 0 | 0 | 0 |
| Full mock | 7 | 4 | 0 | 4 | 0 | 0 | 0 |

These counts describe the master bank, after 3 duplicates were left out. Besides the 4 full mocks there are 10 objective mocks (all keys VERIFIED), 6 descriptive mocks, 6 Paper I mocks and 33 topic tests. Targets are proposed in the execution plan and await approval. Past-question records are counted separately in section 1A and are not part of these totals.

## 1A. Past-question records

| Class | Computer/IT | Paper I | Total |
|---|---|---|---|
| Official handout samples | 3 | 3 | 6 |
| Candidate-recalled | 21 (9 MCQ, 12 descriptive) | 13 | 34 |
| AI questions | 0 | 0 | 0 |

## 2. Batch log

| Batch | Date | Work | Checks | Result |
|---|---|---|---|---|
| P2-B00 | Dec 29, 2026 | Created the five project files | Schema valid under JSON Schema 2020-12; 27 test cases passed (3 valid, 24 deliberately broken). Test data was placeholder text and is not part of the bank. | Done |
| P2-B01, part 1 | Dec 29, 2026 | Checked the Phase II pattern, found NABARD's 2023 and 2024 IT syllabus, compared prep-site lists, created the master syllabus | Two advertisement copies agree; NABARD excerpts match where visible; every source ID in the syllabus resolves; 22 topics and 154 subtopics for Paper II, 4 topics and 24 subtopics for Paper I | Done, status PARTIAL |
| P2-B01, part 2 | Dec 29, 2026 | Searched NABARD handouts and recalled papers; created the source catalogue, pattern analysis and question bank | Every record has a source, a locator and an open flag; no recalled item cites an official source; counts come from the bank; 3 MCQ answers checked by script | Done, status PARTIAL |
| P2-B05, extended | Dec 29, 2026 | Paper I guide, 4 project rubrics, 20 essay topics (8 with full essays), 12 precis, 12 comprehension sets, 15 letters and memos | 47 items valid against the schema; word counts, rubric totals, question totals and references checked by script; figures from 8 sources matched to the page | Done, status PARTIAL |
| P2-B07, extended | Dec 29, 2026 | Paper II Part A: notes, 20 programs, 100 MCQs and 15 descriptive questions for T01, T02, T03, T08 and T14 | 115 items valid against the schema; all programs run; 79 MCQ keys checked by running, recalculation or source, 21 by reasoning only; programs inside answers run; marks and word counts checked by script | Done; 79 VERIFIED, 36 PARTIAL |
| P2-B08, extended | Dec 29, 2026 | Paper II Part B: notes, 11 SQL scripts, 4 Python programs, 100 MCQs and 15 descriptive questions for T09, T17, T18, T19 and T20 | 115 items valid against the schema; all SQL run on PostgreSQL 16 and output captured; 75 MCQ keys checked by SQL, recalculation or source; SQL inside answers run; charts viewed | Done; 75 VERIFIED, 40 PARTIAL |
| P2-B09, extended | Dec 29, 2026 | Paper II Part C: notes, 12 Python and 2 C programs, 100 MCQs and 15 descriptive questions for T06, T07 and T11 | 115 items valid against the schema; all programs run and output captured; subnets compared with Python's ipaddress module; 87 MCQ keys checked by recalculation or source; main calculated figures in 12 answers checked by script | Done; 87 VERIFIED, 28 PARTIAL |
| P2-B10, extended | Dec 29, 2026 | Paper II Part D: notes, 12 Python programs, 100 MCQs and 15 descriptive questions for T13, T15, T16 and T21; dated table of RBI, CERT-In, NIST, NABARD and data protection facts | 115 items valid against the schema; all programs run; 70 MCQ keys checked by code or source; figures in 10 answers checked by script; option lengths balanced; 10 of 13 sources opened, one of them in a hosted copy | Done; 70 VERIFIED, 45 PARTIAL |
| P2-B11, extended | Dec 29, 2026 | Paper II Part E: notes, 13 Python programs, 80 MCQs and 12 descriptive questions for T04, T05, T10 and T12; coverage audit of all 21 topics | 92 items valid against the schema; every numerical recomputed by code and compared with NumPy or SciPy where possible; 53 MCQ keys checked by code or source; figures in 9 answers checked by script; all 552 questions mapped to subtopics | Done; 53 VERIFIED, 39 PARTIAL. Audit: 3 missing, 10 without a question, 40 thin, 9 without a verified key |
| P2-B12, extended | Dec 29, 2026 | Master bank of 598 items; 3 duplicates left out; 2 new essays; 6 blind solvers for 478 MCQs; 6 reviewers for 120 written answers; 32 topic tests; 26 mocks; answer book; audit report | Blind answers matched all 478 keys; 39 keys raised to VERIFIED (22 by source, 17 by program); 102 review issues corrected in the bank and the Part files; bank and mocks valid against the schema; 27 script checks on the finished files pass | Done; 402 MCQs VERIFIED, 76 PARTIAL; all 120 written answers PARTIAL |
| P2-B13 | Dec 29, 2026 | Offline website in its own folder: study pages, 32 topic tests, 26 mocks, written practice, mistake notebook, revision tracker, results, backup and README | Website data equals the master bank, mock and topic test files; 48 browser checks pass in Chrome 159 with the network off, on the copy extracted from the ZIP; planted Phase I records unchanged | Done; Phase I design not applied (O42) |
| P2-B14 | Dec 29, 2026 | Part F: notes, 32 MCQs and 4 descriptive questions for the 13 empty subtopics; repeats removed from the full mocks; website 2.0 with a new design | 30 MCQ keys matched to a source or tested by a program; 12 program checks pass; 27 checks of bank, papers and answer book pass; 56 website checks in Chrome pass with the network off, on the copy extracted from the ZIP | Done; 30 VERIFIED, 6 PARTIAL. Closes O39 (repeats) and O42 (design) |
| P2-B15 | Dec 29, 2026 | Independent audit of the delivered website and all content; report; repaired package 2.1 | 510 of 510 MCQs solved without the key agree; 103 content corrections and 2 new lesson sections; 38 website faults found by review and repaired; on the extracted package 56, 24 and 28 browser checks, 2,141 score cases and 12 structure checks pass |

## 3. Open items

| ID | Open item | Effect | Owner | Closes in |
|---|---|---|---|---|
| O01 | Phase I rules, schema and app files not available | Phase I reuse has not started; schema stays a draft | User | P2-B01 |
| O02 | Advertisement read in two hosted copies that agree; nabard.org PDFs could not be opened | Exam facts stay PARTIAL | User or Claude | P2-B01 |
| O03 | 2026-27 Computer/IT syllabus not seen | Topic list rests on NABARD's 2023 and 2024 files | Claude | Gate 2 |
| O05 | Paper I mark split for 2026-27 not stated | Assumption A01 in use, now 40/30/30 from recalled papers | Claude | Gate 3 |
| O06 | Split of 15-mark and 10-mark questions among the 6 not stated | Assumption A02 in use | Claude | Gate 3 |
| O07 | Treatment of unanswered MCQs not stated | Assumption A03 in use | Claude | Gate 3 |
| O08 | Word limits not stated for 2026-27 | Assumption A05 in use | Claude | Gate 3 |
| O09 | NABARD marking scheme not found | Rubrics are written for this lab | Claude | Stays flagged |
| O10 | Bank targets and milestone dates need approval | Plan may change | User | Gate 0 |
| O11 | Business rules BR01 to BR11 are written but not yet automated | JSON Schema alone does not check totals or cross-references | Claude | P2-B02 |
| O12 | The plan gives every topic 10 MCQs, while the syllabus now rates topics HIGH, MEDIUM or LOW | Bank may spend effort on low-priority topics | User | Gate 0 |
| O13 | NABARD's 2025 IT syllabus file not read | Its match with the 21 topics rests on a prep site | User or Claude | P2-B01 |
| O14 | The IT Act itself has not been read; one search extract supports the lesson | Section numbers could be wrong | Claude or user | Before use |
| O15 | No recalled IT paper found for 2023, 2024 or the 2025 cycle | Pattern analysis rests on 2021 and 2022 only | User or Claude | Gate 2 |
| O16 | 51 of the 60 recalled MCQs from 2021 and 2022 not seen; ixamBee needs a login | MCQ topic counts are not a fair sample | User | Gate 1 |
| O17 | T03 may deserve High priority for descriptive answers | Changes the content plan | User | Gate 0 |
| O18 | No person has reviewed the Paper I model answers | All 47 items stay PARTIAL | User | Gate 1 |
| O19 | SHG and RIDF figures (P2-S053, P2-S054) seen only in search excerpts | Used in essays 6 and 8 | User or Claude | Before use |
| O20 | The schema has no type for an essay outline without a model answer | 12 outline-only topics are in the Markdown file and not in the data file | Claude | Gate 0 |
| O21 | 12 Part A MCQ keys rest on reasoning without a technical source | They stay out of mocks until sourced | Claude | Gate 1 |
| O22 | No person has reviewed the 15 Part A model answers | They stay PARTIAL | User | Gate 1 |
| O23 | 480 MCQs and 72 descriptive questions now cover all 21 topics, against first targets of 210 and 42 | The targets in the plan need a formal decision | User | Gate 0 |
| O24 | 19 Part B MCQs rest on reasoning alone or on an unreviewed passage | They stay out of mocks | Claude | Gate 1 |
| O25 | No person has reviewed the 15 Part B model answers | They stay PARTIAL | User | Gate 1 |
| O26 | Several 10-mark answers are longer than the recalled 400-word limit | Learner must shorten them in the exam | User | Gate 1 |
| O27 | Spark and Hadoop were not run | Those sections rest on official guides | Claude | Stays flagged |
| O28 | 8 Part C MCQs rest on reasoning alone | They stay out of mocks | Claude | Gate 1 |
| O29 | No person has reviewed the 15 Part C model answers | They stay PARTIAL | User | Gate 1 |
| O30 | Six long references in Part C were read only in part | Points used were in the part that was read | Claude | Stays flagged |
| O31 | 15 Part D MCQs rest on reasoning alone or on a source not read at the publisher's address | They stay out of mocks | Claude | Gate 1 |
| O32 | No person has reviewed the 15 Part D model answers | They stay PARTIAL | User | Gate 1 |
| O34 | Time-sensitive facts in Part D were checked on Dec 29, 2026 | Check again in the week before the exam | User | Before exam |
| O35 | 22 Part E MCQs rest on reasoning alone | They stay out of mocks | Claude | Gate 1 |
| O36 | No person has reviewed the 12 Part E model answers | They stay PARTIAL | User | Gate 1 |
| O37 | Coverage audit: 0 missing, 0 without a question, 40 thin, 6 without a verified key, of 148 subtopics | See PHASE2_COVERAGE_AUDIT.md for the list and a repair order | Claude, after the user agrees | Gate 1 |
| O38 | The solvers and reviewers were AI agents of the same family as the author | Agreement is supporting evidence only; a person should check a sample | User | Gate 1 |
| O43 | The website was tested only in Chrome | Edge uses the same engine; Firefox and Safari are untested | User or Claude | Before use there |
| O45 | No person has reviewed any part of the lab; all reviewers were AI of the same kind as the author | Shared errors can remain | User | Gate 1 |
| O46 | The last 4 rewordings, the RBI rows, MCQ-0365, two new lesson sections and two small website repairs were checked by the author only | Small risk of a slip | User or Claude | Gate 1 |
| O47 | 75 subtopics were judged thin in depth before the corrections and were not rated again | Weak preparation for those points | Claude, after the user agrees | Gate 1 |
| O48 | Real devices, other browsers, touch, printing and screen readers were not tested | Use there is untested | User | Before use there |

Closed in P2-B15: O33 (both RBI documents read at RBI; paragraphs after 231 of the commercial bank Directions remain unread), O40 (corrections reviewed), O41 (both statements confirmed) and O44 (Part F solved and reviewed separately).

## 4. File register

| File | Version | Status |
|---|---|---|
| `PHASE2_SPECIFICATION.md` | 1.0 draft 6 | Awaiting Phase I alignment |
| `PHASE2_PROGRESS_TRACKER.md` | Live | Updated every batch |
| `PHASE2_SOURCE_POLICY.md` | 1.0 draft 12 | Awaiting Phase I alignment |
| `PHASE2_DATA_SCHEMA.json` | 1.0.0-draft.1 | Tested; awaiting Phase I alignment |
| `PHASE2_EXECUTION_PLAN.md` | 1.0 draft 13 | Awaiting approval |
| `PHASE2_MASTER_SYLLABUS.md` | 1.1 | PARTIAL; 14 items not confirmed |
| `PHASE2_MASTER_SYLLABUS.json` | 1.1 | Same data as the Markdown file |
| `PHASE2_PYQ_SOURCE_CATALOGUE.md` | 1.0 | PARTIAL |
| `PHASE2_PYQ_PATTERN_ANALYSIS.md` | 1.0 | PARTIAL |
| `PHASE2_PYQ_BANK.json` | 1.0 | 40 records, none VERIFIED |
| `PHASE2_PAPER1_GUIDE.md` | 1.1 | Methods, formats, time plan, project rubrics |
| `PHASE2_PAPER1_ESSAYS.md` | 1.2 | PARTIAL |
| `PHASE2_PAPER1_PRECIS.md` | 1.2 | PARTIAL |
| `PHASE2_PAPER1_COMPREHENSION.md` | 1.2 | PARTIAL |
| `PHASE2_PAPER1_LETTERS.md` | 1.2 | PARTIAL |
| `PHASE2_PAPER1_DATA.json` | 1.2 | 47 items, 24 passages, valid |
| `PHASE2_P2A_NOTES.md` | 1.1 | Notes for five topics, with program output |
| `PHASE2_P2A_MCQ.md` | 1.2 | 100 MCQs; 88 keys VERIFIED |
| `PHASE2_P2A_DESCRIPTIVE.md` | 1.2 | 15 questions; PARTIAL |
| `PHASE2_P2A_DATA.json` | 1.2 | 115 items, 7 passages, valid |
| `PHASE2_P2A_CODE.zip` | 1.0 | 20 programs with captured output |
| `PHASE2_P2B_NOTES.md` | 1.1 | Notes for five topics, with SQL output |
| `PHASE2_P2B_CHARTS.png` | 1.0 | Figure used in the notes |
| `PHASE2_P2B_MCQ.md` | 1.2 | 100 MCQs; 81 keys VERIFIED |
| `PHASE2_P2B_DESCRIPTIVE.md` | 1.2 | 15 questions; PARTIAL |
| `PHASE2_P2B_DATA.json` | 1.2 | 115 items, 9 passages, valid |
| `PHASE2_P2B_CODE.zip` | 1.0 | 15 scripts with captured output |
| `PHASE2_P2C_NOTES.md` | 1.1 | Notes for three topics, with solved numericals |
| `PHASE2_P2C_MCQ.md` | 1.2 | 100 MCQs; 92 keys VERIFIED |
| `PHASE2_P2C_DESCRIPTIVE.md` | 1.2 | 15 questions; PARTIAL |
| `PHASE2_P2C_DATA.json` | 1.2 | 115 items, 9 passages, valid |
| `PHASE2_P2C_CODE.zip` | 1.0 | 14 programs with captured output |
| `PHASE2_P2D_NOTES.md` | 1.1 | Notes for four topics, with a dated table of rules |
| `PHASE2_P2D_MCQ.md` | 1.2 | 100 MCQs; 85 keys VERIFIED |
| `PHASE2_P2D_DESCRIPTIVE.md` | 1.2 | 15 questions; PARTIAL |
| `PHASE2_P2D_DATA.json` | 1.2 | 115 items, 7 passages, valid |
| `PHASE2_P2D_CODE.zip` | 1.1 | 12 programs with captured output |
| `PHASE2_P2E_NOTES.md` | 1.1 | Notes for four topics, with recomputed numericals |
| `PHASE2_P2E_MCQ.md` | 1.2 | 80 MCQs; 58 keys VERIFIED |
| `PHASE2_P2E_DESCRIPTIVE.md` | 1.2 | 12 questions; PARTIAL |
| `PHASE2_P2E_DATA.json` | 1.2 | 92 items, 7 passages, valid |
| `PHASE2_P2E_CODE.zip` | 1.0 | 13 programs with captured output |
| `PHASE2_COVERAGE_AUDIT.md` | 1.2 | Missing and thin subtopics |
| `PHASE2_P2F_NOTES.md` | 1.1 | Notes for 13 subtopics |
| `PHASE2_P2F_QUESTIONS.md` | 1.1 | 32 MCQs and 4 descriptive questions with answers |
| `PHASE2_P2F_DATA.json` | 1.1 | 36 items, valid |
| `PHASE2_P2F_CODE.zip` | 1.0 | 2 programs with output |
| `PHASE2_COVERAGE_AUDIT.json` | 1.2 | Question lists for each subtopic |
| `PHASE2_MASTER_QUESTION_BANK.json` | 1.2 | 634 items, 118 sources, 63 passages, valid; the reference copy for all questions |
| `PHASE2_MOCK_TESTS.json` | 1.2 | 26 mocks by item ID, valid |
| `PHASE2_TOPIC_TESTS.json` | 1.2 | 33 tests by item ID |
| `PHASE2_TOPIC_TESTS.md` | 1.2 | Question papers |
| `PHASE2_MOCKS_OBJECTIVE.md` | 1.2 | 10 question papers |
| `PHASE2_MOCKS_DESCRIPTIVE.md` | 1.2 | 6 question papers |
| `PHASE2_MOCKS_PAPER1.md` | 1.2 | 6 question papers |
| `PHASE2_MOCKS_FULL.md` | 1.2 | 4 question papers |
| `PHASE2_ANSWER_BOOK.md` | 1.2 | Keys, explanations, model answers and project rubrics |
| `PHASE2_AUDIT_REPORT.md` | 1.1 | Results and limits |
| `PHASE2_AUDIT_REPORT.json` | 1.0 | Every blind answer, issue and change |
| `PHASE2_KEY_CHECKS.py` | 1.0 | 17 key checks, all pass |
| `NABARD_PHASE2_LAB.zip` | 2.0 | Replaced by the final package. Offline website; open `index.html` after extracting |
| `NABARD_PHASE2_LAB_FINAL.zip` | 2.1 | Offline website after the final audit |
| `PHASE2_FINAL_AUDIT_REPORT.md` | 1.0 | Findings, repairs, tests run, tests not run and open issues |

**Phase I files changed:** none. No Phase I file was opened.

## 5. Decision log

| ID | Date | Decision | Reason |
|---|---|---|---|
| D01 | Dec 29, 2026 | Build a standalone draft schema before seeing Phase I | Lets the setup proceed; alignment happens before any content is written |
| D02 | Dec 29, 2026 | Fix the MCQ format at 5 options | Seen in NABARD's 2020 and 2025 handouts |
| D03 | Dec 29, 2026 | Treat precis and comprehension as separate items that can share a passage | Matches the 2020 split and still allows separate practice |
| D04 | Dec 29, 2026 | Require an open flag on every item that is not VERIFIED | Unverified content cannot be saved without saying why |
| D05 | Dec 29, 2026 | Close O04: T16 to T21 confirmed as NABARD topics | NABARD's 2023 IT syllabus shows all six |
| D06 | Dec 29, 2026 | Add P2-T22 for current developments and Acts | NABARD's syllabus note says they may be asked |
| D07 | Dec 29, 2026 | Set separate priorities for the two parts of Paper II | The parts share topics and test them differently |
| D08 | Dec 29, 2026 | Change A01 to essay 40, precis 30, letter 30 | Several prep sites agree for 2021, 2024 and the 2025 cycle; the 2020 split is older |
| D09 | Dec 29, 2026 | Keep past questions as paraphrased source records outside the app data | Keeps recalled wording separate from checked content |
| D10 | Dec 29, 2026 | Write all Paper I content in one extended batch | The user asked for the complete set, which overrides the limit of 2 sets per batch |
| D11 | Dec 29, 2026 | Rubrics are project rubrics: essay 40, precis 30, comprehension 20, letter 30 | Follows assumption A01; no official scheme was found |
| D12 | Dec 29, 2026 | Write Part A in one extended batch | The user asked for the complete set |
| D13 | Dec 29, 2026 | Mark an MCQ VERIFIED only when its key was run, recalculated or matched to a source | Follows section 4 of the source policy |
| D14 | Dec 29, 2026 | Use PostgreSQL 16 for all SQL | It is free and could show real isolation levels, deadlock and foreign tables |
| D15 | Dec 29, 2026 | State one fixed rule for round robin arrivals, SCAN and register timing | Books differ, and the answer depends on the rule |
| D16 | Dec 29, 2026 | Teach the RBI Directions of Jul 31, 2026 as current and the 2016 and 2023 documents as history | The new Directions repeal the earlier ones for commercial banks |
| D17 | Dec 29, 2026 | Judge coverage by subtopic with fixed rules and keep the mapping as data | Totals by topic hide gaps, and the app can use the mapping |
| D18 | Dec 29, 2026 | Keep PARTIAL MCQs out of all mocks and repeat 18 VERIFIED ones in the full mocks | A disclosed repeat is safer than an unconfirmed key |
| D19 | Dec 29, 2026 | Do not raise a key to VERIFIED because a blind solver agreed | The solver can share the author's mistake |
| D20 | Dec 29, 2026 | Correct the Part files together with the bank | Two versions of one answer would confuse the learner |
| D21 | Dec 29, 2026 | Stop the clock when the learner leaves a test or the computer sleeps for more than 2 minutes, and say so | An interrupted study session should not destroy a mock |
| D22 | Dec 29, 2026 | Storage names start with `nabard_p2_lab_v1_`, and the lab never lists other names | Phase I progress can share the browser safely |
| D23 | Dec 29, 2026 | Leave recalled past questions out of the tests | They are not official and most answers are unconfirmed |
| D24 | Dec 29, 2026 | Give the website its own design in the style of a learning platform | The user asked for this; the Phase I design is no longer needed |
| D25 | Dec 29, 2026 | Keep unsaved work as a separate copy when two tabs hold the same test | Neither version is lost, and the learner chooses |

## 6. Update rule

At the end of every batch, update the header, content counts, batch log, open items, file versions and decisions. Closed open items move to the batch log with the date and evidence.
