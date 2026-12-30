# Phase II Final Audit Report

**Product:** NABARD Grade A 2026-27 Phase II (Computer/IT) Exam Lab, website version 2.1  
**Package:** `NABARD_PHASE2_LAB_FINAL.zip`  
**Audit date:** Dec 29, 2026  
**Report version:** 1.0

## 1. Result

- No wrong answer key was found in the 510 MCQs. One question had a second correct option, and it was corrected.
- One lesson had a wrong formula. It was corrected.
- The website had faults that could lose work. The two most serious ones appeared when the browser had no storage space left. All confirmed faults were repaired.
- Every confirmed error in this report was fixed. Section 9 lists what is still open, and section 8 lists what was not tested.
- **The reviewers were AI, of the same kind as the author. No person has checked the lab.**

## 2. What was audited and how

1. The audit started from the ZIP delivered as version 2.0, not from the working files.
2. Ten separate AI reviewers read the material: four for MCQs, two for descriptive answers, one for Paper I, two for lessons and syllabus depth, one for the website. They had no web access and did not see earlier reviews.
3. The MCQ reviewers first solved every question without the key. Only then did they see keys and explanations.
4. The author checked every finding before changing anything.
5. An eleventh reviewer, who had taken no part, checked the first 99 content corrections. The website reviewer checked the repaired website three more times.
6. Agreement between AI reviewers never turned an unconfirmed key into a confirmed one. That needs a source, a calculation or a program.

## 3. Results by area

### 3.1 Syllabus coverage

- All 21 topics of NABARD's earlier IT syllabus have a lesson, MCQs and a written question. The two added topic groups for current rules and Paper I also have lessons.
- The reviewers judged the depth of the lessons for 178 subtopics before the corrections: 99 good, 75 thin, 4 missing. Where both judged the same subtopic, the better rating counts here. Appendix D lists each thin or missing one with the reason.
- The corrections added the missing points on IT law, tone and purpose, and about 30 further gaps. Two short sections were then added for the last subtopics rated missing: devices (lesson A1) and data quality (lesson B6). They hold standard concepts written by the author and were not reviewed by anyone else. **Depth was not rated again, so thin lessons remain.**
- By number of questions, 40 of 148 subtopics are thin and 6 have no confirmed key. That has not changed.
- **The official 2026-27 Computer/IT syllabus was searched for again and not found.** Coverage is measured against NABARD's 2023 and 2024 files.

### 3.2 MCQ keys and explanations

| Check | Result |
|---|---|
| Solved without the key | 510 of 510 agree with the key |
| Keys confirmed by source, calculation or program | 433 |
| Keys not confirmed | 77; labeled in the lab and in no mock |
| Wrong keys | 0 |
| Questions corrected | 17 (18 changes: 13 explanations, 3 stems, 2 options) |
| Position of the key, options 1 to 5 | 101, 103, 102, 102, 102 |
| Key is the single longest option | 109 of 510 |

- MCQ-0302 was the only real error. Option "13" also decrypts every message, because it is a second valid RSA exponent. It is now "11", and a program confirmed that only the key works.
- MCQ-0365 moved from unconfirmed to confirmed after RBI's own text was read.

### 3.3 Model answers and rubrics

| Set | Reviewed | Errors | With gaps or unclear points | Corrected |
|---|---|---|---|---|
| Descriptive answers | 75 | 0 | 23 | 23 (29 changes) |
| Paper I items | 49 | 0 | 8 | 8 |

- Eleven prompts gave marks for something they did not ask, or asked for a calculation without giving data. The prompts now match the model answers and rubrics.
- 120 rubric criteria worth 2 marks allowed up to 1 mark for the lowest level. The bands are now 0 to 0.5, 0.5 to 1.5 and 1.5 to 2.
- The precis range changed from 110 to 135 words to 108 to 132, which is 10% either side of 120. All 12 model answers fit.
- Rubric totals equal the marks of every question.
- The rubrics belong to this project. NABARD's marking scheme was not found.

### 3.4 Lessons and facts

- 76 lessons and note files were reviewed: 1 error, 13 unclear points and 29 gaps. All 43 were corrected, and one dated rule was added.
- The error was in lesson D8: the Attention formula lacked the transpose of K.
- Four facts were confirmed at official pages: the AI-based monsoon forecast pilot (PIB), RBI's rules on customer liability, RBI's technology Directions for all-India institutions, which name NABARD, and RBI's guidance on model risk of Dec 3, 2026. The last two were known only from extracts before.
- The statement on the Information Technology Act rests on a search extract. The Act was not opened, and the lesson says so.

### 3.5 Code and SQL

| Check | Result |
|---|---|
| C, C++, Java and Python programs run again | 65 of 65 give the stored output |
| SQL steps run again on PostgreSQL 16.16 | 60 of 60 equal the stored output and the lessons |
| Programs printed in lessons | Equal to the files, except two files that are not printed |
| MCQs with full programs or SQL | 18 programs and 8 queries print the key |
| MCQs with short fragments | 0281 and 0282 were completed and run; 0099, 0255, 0256 and 0332 were judged by reasoning |

`OverrideDemo.java` must be compiled with `javac` first, as its instructions say. It fails if started directly from the source file.

### 3.6 Mock structure

- 12 independent checks pass on the data; they cover 26 mocks: 10 objective, 6 descriptive, 6 Paper I and 4 full.
- Objective papers have 10 questions of 1 mark and 20 of 2 marks. Written Paper II offers six questions with a choice of four.
- No unconfirmed key is in a mock, and no question is in two mocks.

### 3.7 Scoring

- 2,141 random and extreme answer sheets were scored by the lab and by a separate Python program. There were 0 differences.
- Scores ranged from -12.5 to 50. A wrong answer costs 0.25 or 0.5, and a blank costs nothing. The rule for blanks is a project assumption.

### 3.8 Timers, autosave, backup and offline use

These results come from Chrome 159 on Linux with the network switched off. Long waits were tested by moving the browser clock.

| Area | Result |
|---|---|
| Three clocks of a full mock | Separate; each part closes at its own limit |
| Clock after a long gap | 119 seconds counted, 121 seconds left out with a message |
| Autosave | About 0.8 seconds after typing |
| Reload, Back, closing the tab | Text and time kept |
| Chrome stopped by force | Text typed 7 seconds earlier was kept; text typed 1.5 seconds earlier was lost |
| Backup and restore | Round trip, merge, replace and undo pass; damaged, foreign and altered files are refused or made safe |
| Same test in two tabs | The older tab locks; unsaved work is kept as a separate copy |
| Storage full | Work stays in memory, is listed and can be exported; it is stored when space returns |
| Phase I progress | A record with a Phase I name stayed unchanged; the lab uses only its own names |
| Network | No page asked for an outside address |

## 4. Website faults found and repaired

The first review found 24 faults. The repairs were then checked, and each check found further faults, some caused by the repairs and some older.

### First review

| No. | Severity | Fault | Status |
|---|---|---|---|
| W1 | critical | When the browser refuses to save (storage full), Submit, time-out and "Save and leave" drop the in-memory attempt and reload the last stored copy. All work since the last good save is lost. | Fixed |
| W2 | major | Saving the rubric marks of one written answer redraws the result page and erases unsaved marks and notes in the forms of the other answers. | Fixed |
| W3 | major | If the Submit dialog is open when another tab takes over the attempt, the dialog still works in the locked tab. end() runs without saving, so counts and mistakes are recorded, and are recorded again at the real submit. | Fixed |
| W4 | major | "I revised it and remember it" has no same-day check. The button is redrawn in the same place, so a double click counts as two revisions and skips the 1-day step. Repeated clicks reach 45 days on one day. | Fixed |
| W5 | major | For progress that has no "days" record (version 1.0 progress before the first finished activity in 2.0), export writes days:{} with format 2. "Replace" then stores {} and the derived history is lost. | Fixed |
| W6 | major | An imported attempt whose parts are all "done" but has no finish time passes the check. Opening it moves cur past the last part and stores that. From then on Home and Practice crash at every start. | Fixed |
| W7 | minor | Redo of a paste, and undo of a deletion, count as typed characters. | Fixed |
| W8 | minor | The "Saved at" text is a live region (role=status) and changes about every 5 seconds even when nothing was typed, so a screen reader may read it through the whole exam. | Fixed |
| W9 | minor | Keyboard focus falls to the page body after "Check answer", "Clear answer" and "Do not count this answer", because the pressed button is redrawn. | Fixed |
| W10 | minor | A malformed address stops the start. | Fixed |
| W11 | minor | After the last notebook entry of the filtered topic is removed, the filter stays on that topic while the list shows "All", so other entries are hidden and "All" cannot be chosen again. | Fixed |
| W12 | minor | A saved record that cannot be parsed is replaced by the next save, although the message says it "was left untouched". The message itself is not shown. | Fixed |
| W13 | minor | Notebook notes and self-marking notes have no length limit on the page, but import and Undo cut them at 5,000 characters without a message (lesson notes at 200,000). | Fixed |
| W14 | minor | An attempt that is running in one tab writes itself back after "Delete all Phase II progress" in another tab. By code reading this also holds for a deleted attempt and for "Replace". | Fixed |
| W15 | minor | Finishing a lesson, marking it as unread and finishing it again adds a lesson to the day each time. "Mark as unread" takes nothing back. | Fixed |
| W16 | minor | README says that a day counts for the streak if you finish a test. A test with only blank answers does not count. | Fixed |
| W17 | minor | Home left open past midnight keeps the goal, plan and greeting of the day before until the page is opened again. | Fixed |
| W18 | minor | If time runs out in part 1 or 2 of a full mock while the Submit dialog is open, the dialog stays over the start page of the next part. Pressing Submit then does nothing. | Fixed |
| W19 | minor | Import accepts numbers and dates without upper limits, numeric answers and changed choice rules. | Fixed |
| W20 | minor | Undo replaces everything with the state before the last import or deletion, so tests taken after that moment disappear. Nothing asks or says so. (A second press brings them back until the page is closed.) | Fixed |
| W21 | minor | The dialog has no accessible name. | Fixed |
| W22 | minor | The last column of both revision tables has an empty header cell. | Fixed |
| W23 | minor | "Your text saves within a second" is true for reload, Back and closing, but Chrome writes storage to the disk later. | Fixed |
| W24 | minor | Undo ignores the result of the restore and always says "Your earlier progress is back." | Fixed |

One more fault came from the first repairs: the Revise page scrolled sideways on a phone. It was found by the author's tests and fixed.

### Second review, of the repaired website

The critical and major faults here belonged to the first repair of the storage fault, so that repair had been incomplete.

| No. | Severity | Fault | Status |
|---|---|---|---|
| X1 | critical | A test that is started while storage is full is never added to the index, so it is not listed and the export leaves it out. The page tells the learner to export a backup, and that backup does not hold the work. | Fixed |
| X2 | major | save() writes to #say when a save fails, but the start page has no #say. The first press on Start throws and nothing happens. | Fixed |
| X3 | major | The memory copy of a locked or wiped tab is kept and is written by the next successful save there. It overwrites newer work of the other tab, or brings a deleted attempt back. | Fixed |
| X4 | minor | "Add to mistake notebook" inside the rubric form still discards unsaved marks and notes of the page (reported before from code only, now reproduced). | Fixed |
| X5 | minor | The red storage warning stays on the exam page after saving works again. | Fixed |
| X6 | minor | Delete all progress leaves nabard_p2_lab_v1_att_<id>_damaged records behind. | Fixed |
| X7 | minor | Records that are valid JSON with a wrong shape stop Home (this was so before the fixes and was not reported). | Fixed |
| X8 | minor | An attempt id that is a list, such as ["abcdefg"], passes the id check and the attempt can then not be deleted (also so before the fixes). | Fixed |

### Third review

| No. | Severity | Fault | Status |
|---|---|---|---|
| Y1 | major | If the lab is opened or reloaded while storage is completely full, the write probe fails and the lab acts as if storage were blocked. All saved progress is hidden, the export is empty, and "Delete all" deletes nothing but says that it did. | Fixed |
| Y2 | minor | A result page whose finished attempt is unsaved loses new rubric marks if another tab opens the same test. The marks go to the older, unfinished attempt, and the page jumps to the running test and takes it over. | Fixed |
| Y3 | minor | The red storage warning stays on the Backup page after Delete all, although nothing is unsaved. | Fixed |
| Y4 | minor | An entry that is an empty object passes the shape check and can stop a page. Only a damaged or edited record can cause this. | Fixed |

### Fourth review, of the release candidate

All earlier faults were confirmed as fixed. Two minor points were left: a hand-damaged settings record could stop Home, and one message named a page wrongly. Both were corrected after this review and tested by the author's script; the message itself was not triggered in a test.

| No. | Severity | Fault | Status |
|---|---|---|---|
| Z1 | minor | A settings record with an exam date that is not text stops Home. It cannot come from the page or from an import, which both check the date. | Fixed |
| Z2 | minor | The message "Open it again from the Results page" names a page that the menu calls Progress. | Fixed |

## 5. Content corrections

- 99 corrections came from the first review. Appendix C lists them.
- The eleventh reviewer accepted 95 of them. The other 4 were corrected again: the questions P2-DES-0037 and P2-DES-0043 now give all data and name the results wanted, the answer P2-DES-0058 says that only POST needs a key for safe repeats, and lesson D1 no longer overstates how the IT Act points were checked.
- These last 4 changes, the two new sections in lessons A1 and B6, the rows on RBI's rules and the change to MCQ-0365 were checked by the author only.

## 6. Earlier claims that were wrong

- Version 2.0 was delivered with 56 passed browser checks. Those checks did not cover full storage, two tabs with unsaved work or repeated clicks, so they missed the faults in section 4.
- The version 2.0 message "Saved" could appear although nothing had been stored.
- Lesson D1 listed RBI's Directions for commercial banks as read in a hosted copy, although RBI's own page had been read later. The row is corrected.

## 7. Tests run on the final package

These were run on a copy extracted from `NABARD_PHASE2_LAB_FINAL.zip`, and again after this report was added to the package. The network was off in all browser tests. The independent website reviewer tested the release candidate before the last two small repairs and the two new lesson sections; only the author's tests cover those.

| Test | Result |
|---|---|
| Browser checks of all main functions | 56 of 56 |
| Checks for the first 24 faults | 24 of 24 |
| Checks for the later faults | 28 of 28 |
| Score comparison | 2,141 cases, 0 differences |
| Structure of mocks, topic tests, rubrics and sources | 12 of 12 |
| Website data equal to the checked files | Yes: 634 items, 510 MCQs, no unconfirmed key in a mock |
| Checks of bank, papers and answer book | 27 of 27 |
| Programs run again from the package | 65 of 65 programs and 60 of 60 SQL steps |

## 8. Not tested

- Firefox, Safari, Edge, Windows, macOS, Android or iOS
- A visible browser window, touch input, printing, or an input method for another script
- A real screen reader. Names, keyboard use and contrast were checked by script only
- A real 90-minute sitting and real computer sleep
- Storage that fills up in normal use. The tests filled it on purpose
- A real user profile from version 1.0 or 2.0. Old records were built for the test
- Typing speed after undoing a deletion (fault W7). The code covers it; undo and redo of a paste were run
- The same test opened in a second tab while the browser cannot even store the small lock record
- Spark, Hadoop, MySQL, Oracle, SQL Server and Power BI
- NABARD's exam software. The screens are this project's own design

## 9. Unresolved issues

| No. | Issue | Effect | What would close it |
|---|---|---|---|
| U1 | No person has reviewed any part | Errors that AI reviewers share can remain | A teacher checks a sample, starting with the 77 unconfirmed keys and the written answers |
| U2 | 77 MCQ keys are not confirmed | They stay out of all mocks | A source or calculation for each |
| U3 | The 2026-27 Computer/IT syllabus was not found | A changed topic could be missing | NABARD's current file |
| U4 | The advertisement was read in hosted copies only | Dates and pattern stay partly confirmed | NABARD's own PDF |
| U5 | Paper I split of 40, 30 and 30, the mix of 15-mark and 10-mark questions, blank answers without penalty, and word ranges are assumptions | Mock papers may differ from the real paper | An official statement |
| U6 | NABARD's marking scheme was not found | Self-marks are estimates | An official scheme |
| U7 | Thin lessons and questions (section 3.1, Appendix D) | Weak preparation for those points | More lessons and MCQs |
| U8 | The IT Act was not opened, and data protection rules rest on an official summary | Section numbers could be wrong | Read both official texts |
| U9 | Figures for self-help groups and RIDF (P2-S053, P2-S054) were seen only in search extracts | Used in essays 6 and 8 | Read NABARD's reports |
| U10 | RBI's Directions for commercial banks were read up to paragraph 231 | Later paragraphs are not reflected | Read the rest |
| U11 | Two descriptive answers contain example figures that cannot be reproduced exactly (P2-DES-0051 and P2-DES-0057) | They are illustrations | Replace with a program |
| U12 | Neighboring rubric bands share their border value, and the lowest levels use general wording | Two people may mark the same answer differently | A trial with real answers |
| U13 | US and UK spelling are mixed in the lessons | Style only | One editing pass |
| U14 | If the list of attempts is damaged so badly that no name can be read, stored attempts cannot be listed again | Very rare; the damaged copy is kept | Regular backups |
| U15 | Marks and notes typed in the marking form are lost if the page is reloaded before saving | The form shows "Not saved yet" | Save each form |
| U16 | Rules, dates and figures can change before the exam | Facts may be out of date | Check again in the week before the exam |

## 10. How to install

1. In the old version, export a backup.
2. Extract `NABARD_PHASE2_LAB_FINAL.zip` into its own folder, outside the Phase I folder.
3. Open `index.html`. If your earlier progress does not appear, import the backup.

## Appendix A. Files changed

The master bank, mock and topic test files, question papers, answer book, Part and Paper I files, lessons, `d01_rsa_dh.py` (one comment), the website and its README were changed. No Phase I file was opened or changed.

## Appendix B. Severity

- **Critical:** work can be lost in a situation that can happen in use.
- **Major:** a wrong result, wrong record or blocked page.
- **Minor:** a small or rare fault.
- For content, **error** means wrong, **gap** means something is missing, and **clarity** means that the text can mislead.

## Appendix C. Content corrections

| Item | Part changed | Kind | Reason |
|---|---|---|---|
| P2-MCQ-0004 | explanation | clarity | Read literally, this says all four stages always run, but the next sentence says a build can stop after any stage. Only the order is fixed. |
| P2-MCQ-0029 | explanation | clarity | The equalities are not exact (292.57 and 6.85). One result is rounded down and the other up, and the text does not say so. |
| P2-MCQ-0445 | explanation | clarity | The explanation stops before the figure in the key. It gives no tail area, so it does not show why 2.3% is right or why 5.0% (both tails, rounded) is ... |
| P2-MCQ-0213 | stem | gap | No window size is given in the stem or in the passage. 'This window' points to an earlier question, so the item lacks its referent when shown alone ... |
| P2-MCQ-0213 | explanation | gap | The window of 7 is never stated or derived, so the learner cannot see where 14 comes from. |
| P2-MCQ-0232 | explanation | gap | The explanation rejects two wrong options but never mentions fragmentation, which is the point of the key. |
| P2-MCQ-0108 | explanation | clarity | Recoverability needs every reader to commit after its writer. T2 also reads B from T1 (w1(B) before r2(B)), and this pair is not mentioned, so the ... |
| P2-MCQ-0268 | explanation | clarity | The waits are listed by job name (A, B, C, D) directly after a running order in which D comes before C, so 9 can be read as the wait of D. |
| P2-MCQ-0269 | explanation | clarity | The waits follow the order A, B, C, D, but the text has just given the order A, D, B, C. Read in that order, D would wait 7, which is wrong. |
| P2-MCQ-0272 | explanation | clarity | Q takes 2 more before it ends, so it holds and returns 5. Only the net gain over the 3 free licences is 3. |
| P2-MCQ-0291 | explanation | gap | States the rule but never shows how 8 results, so a learner with another count cannot find the mistake. |
| P2-MCQ-0292 | explanation | gap | States the rule but never shows how 6 results. |
| P2-MCQ-0296 | explanation | gap | Gives the order but not the distances that add up to the key. |
| P2-MCQ-0471 | option | clarity | The passage calls the list useless because it shows all 40,000 loans, so this option describes the same fault from the other side. |
| P2-MCQ-0472 | explanation | clarity | Too broad. An expert system also rests on expert rules and a geographic information system on map data, and both are among the options. |
| P2-MCQ-0302 | option | error | Two options are right. d = 13 also decrypts every message, because 7 x 13 = 91 leaves 1 when divided by lcm(2, 10) = 10. |
| P2-MCQ-0175 | stem | clarity | Hadoop does not guarantee how often a combiner runs. If output is spilled in parts that are not combined again, a map task can send more than one ... |
| P2-MCQ-0486 | stem | clarity | The answer holds only if the job accepts an event that is this late, as the explanation itself says. The stem gives no allowed delay. |
| P2-DES-0001 | answer | clarity | The loader is credited with creating the process. The kernel creates the process (fork on Unix); the loader then fills its address space (exec). |
| P2-DES-0001 | prompt | gap | Rubric C4 gives 2 of 10 marks for static and dynamic linking, which the question never asks for. |
| P2-DES-0003 | prompt | gap | Rubric C2 gives 2 of 10 marks for subtraction by addition and the overflow rule, and C4 gives 1 for rounding. The question asks for none of these. |
| P2-DES-0006 | prompt | gap | Rubric C4 gives 3 of 15 marks for load factor, deleted markers and rehashing, which the question does not ask for. |
| P2-DES-0007 | answer | clarity | This holds only for that one pointer. If a second pointer holds the same address, freeing through it is still a double free, so "prevents" is too ... |
| P2-DES-0007 | answer | clarity | This defines use after free. A dangling pointer is one that still holds the address of released memory, whether or not it is used. |
| P2-DES-0008 | prompt | gap | Rubric C2 (2 marks, typical costs) and C4 (2 marks, program and one trap) reward content the question does not ask for, 4 of 10 marks in total. |
| P2-DES-0009 | answer | clarity | "They" now refers to Error and its subclasses. Errors such as OutOfMemoryError are serious conditions of the JVM and do not usually mean a ... |
| P2-DES-0024 | answer | clarity | The table shows only district and quarter, but slice and dice below use a product dimension (crop, dairy) that the learner cannot see. |
| P2-DES-0029 | answer | clarity | An author's note about testing stands inside the model answer. A learner who copies the answer would copy it, and it earns nothing. |
| P2-DES-0031 | prompt | gap | Rubric C1 gives 2 of 15 marks for two reasons for layering, which the question does not ask for. |
| P2-DES-0037 | prompt | gap | Rubric C3 gives 3 of 15 marks for replacement, write policy and types of miss, which the question does not ask for. |
| P2-DES-0038 | answer | clarity | At the 1 microsecond cost used in the answer's own example, a few thousand interrupts take under 1 per cent of a processor. |
| P2-DES-0042 | prompt | gap | The prompt says the state is given, but gives no state and no request. The 5-mark criterion C3 asks for the need, the safe order and the request ... |
| P2-DES-0042 | answer | clarity | I enumerated all six orders. P3, P2, P1 is also safe. A learner who finds it could mark a correct result as wrong. |
| P2-DES-0043 | prompt | gap | No times or rates are given, although C2 and C4 ask for a 'correct access time' and a 'correct result'. |
| P2-DES-0043 | rubric | clarity | The prompt asks for virtual memory to be explained, but no criterion names it. A learner cannot see where these marks are given. |
| P2-DES-0044 | answer | gap | The prompt asks for thrashing to be explained, but the text never says what it is: the system spends its time moving pages and does little work. |
| P2-DES-0049 | answer | gap | The top level of C4 asks for current advice with reasons. The answer gives no reason for dropping these two rules, so it does not fully meet its own ... |
| P2-DES-0052 | prompt | gap | No inputs, weights, bias, activation or layer sizes are given, although C1 asks for a 'correct output and parameter count'. |
| P2-DES-0053 | answer | clarity | The numbered list places tagging last and then says that it comes before steps 4 and 5. |
| P2-DES-0053 | answer | clarity | The last section is headed 'Introduction' but describes the start of the service. |
| P2-DES-0054 | answer | gap | The top level of C1 asks for at least five risks linked to banking. Only bias, lack of explanation and drift are linked to a loan or a customer. |
| P2-DES-0055 | answer | clarity | The product is right, but 120 bytes cannot be the size of one LoRaWAN message at the slow, long-range data rates, which carry about 51 bytes of ... |
| P2-DES-0055 | answer | clarity | The last section is headed 'Introduction' but describes the pilot and later growth. A learner could take it for the opening section of an answer. |
| P2-DES-0058 | answer | clarity | Having no session lets any server answer, but it does not make a repeat safe. |
| P2-DES-0068 | answer | clarity | The printed values x2 = 1.7966 and x3 = 1.7963 differ in the fourth decimal place, so the table does not show the claim. |
| P2-DES-0069 | prompt | gap | The seven depths and their spacing are not given, although C2 (4 marks) asks for correct results. |
| P2-DES-0070 | prompt | clarity | The prompt does not say sample or population. The answer uses n - 1 (4.18). |
| P2-COM-0004 | answer | clarity | The question paper asks for own words, but this follows the passage almost item for item ("the weaver's name, the number of hours taken and a ... |
| P2-COM-0006 | answer | clarity | The passage says that half the village would have joined, so "the village" claims more than the text supports. |
| P2-COM-0008 | answer | clarity | The question asks for two steps and the model gives three. A learner could think that three are needed. |
| P2-ESS-0002 | answer | clarity | The opening describes a group of about a dozen women, so twenty others does not fit the group described. |
| P2-LET-0003 | answer | clarity | The complaint letter (P2-LET-0002) reports two kinds of fault: four laptops shut down and two have dead keys. |
| P2-LET-0011 | answer | clarity | In a security instruction, "delete it" can be read as referring to the link, and "its link" and "The link in it" repeat each other. |
| P2-LET-0012 | answer | clarity | Wrong preposition: one informs a person of something. |
| P2-PRE-0003 | answer | clarity | Faulty parallel structure: "burning of straw" does not match "Growing one crop". |
| Lesson A1 | lesson | gap | Two things in the subtopic are absent: character codes (ASCII, Unicode, UTF-8), and the reserved exponents for zero, infinity and NaN. |
| Lesson A2 | lesson | gap | The subtopic is programming language generations, but no generation (1GL to 5GL) is named or matched with the table rows. |
| Lesson A3 | lesson | gap | Separate chaining, quadratic probing and double hashing are never mentioned. A question on hashing normally asks for collision methods to be compared. |
| Lesson A10 | lesson | gap | Optimal substructure is never mentioned in the lesson. It is a required property of dynamic programming, and greedy methods need it too. |
| Lesson A10 | lesson | gap | No formal definition is given, although a descriptive question on asymptotic notation expects one with constants c and n0. |
| Lesson A10 | lesson | gap | The lesson gives no NP-complete problem and does not explain reduction, the method used to prove NP-completeness. |
| Lesson B2 | lesson | clarity | This is stated without the standard exception. WHERE right.key IS NULL keeps only unmatched rows (an anti-join) and is a common exam query, for ... |
| Lesson B5 | lesson | gap | The syllabus subtopic is backup, recovery and administration. This file covers log recovery only, with no full, differential or incremental backup ... |
| Lesson B7 | lesson | gap | Drill-down, a basic OLAP operation, is not in this lesson. It appears only as a reporting term in lesson B10. MOLAP, ROLAP and HOLAP are also absent. |
| Lesson B7 | lesson | gap | A data mart is only a label in the diagram and is never defined. The top-down and bottom-up approaches are not mentioned. |
| Lesson C7 | lesson | clarity | The printed output shows that SRTF has an average response of 0.5, which is faster than round robin's 1.5. |
| Lesson C8 | lesson | gap | The three conditions and the semaphore operations are named without definitions. |
| Lesson C9 | lesson | gap | Demand paging and the steps for handling a page fault are not described, although the lesson uses the fault time in formulas. |
| Lesson C10 | lesson | clarity | The SSTF result (285) depends on an unstated tie. From head 60, requests 72 and 48 are both 12 cylinders away. |
| Lesson D1 | lesson | gap | The topic P2-T22 lists 'Information technology law in India', but this lesson never names the Information Technology Act, 2000. |
| Lesson D2 | lesson | gap | Firewalls, IDS and IPS get two lines. Types of firewall and ways of detection are missing, which a 10-mark question on them needs. |
| Lesson D2 | lesson | gap | The syllabus names malware, but only virus, worm, trojan and ransomware appear. Spyware, rootkit and botnet are absent. |
| Lesson D3 | lesson | clarity | True for RSA and finite-field Diffie-Hellman only. Elliptic curves, named in the same lesson, use about 256 bits. |
| Lesson D4 | lesson | clarity | In TLS 1.3 the handshake keys exist after the two fresh public values, so the server's certificate and signature are already encrypted. |
| Lesson D6 | lesson | clarity | Half of the pruning condition is missing. A branch is cut because its value can be at most 2 while MAX already has 4 from the first branch (alpha 4 ... |
| Lesson D7 | lesson | clarity | 0.1 is the cheapest of the three thresholds tried only. From the printed counts, refusing every loan costs 386 (386 good loans x 1), which is less ... |
| Lesson D7 | lesson | clarity | The credit program compares three thresholds on the test set, which breaks this rule without saying so. |
| Lesson D8 | lesson | error | The transpose of K is missing. As a matrix formula it is wrong: scores are dot products of queries with keys, QK^T, and d is the length of a key. |
| Lesson D8 | lesson | clarity | LSTM was designed to keep information over longer sequences than a plain recurrent network can. |
| Lesson D8 | lesson | gap | No activation function is named, although neural network basics is a syllabus item and a question on it normally asks for them. |
| Lesson D10 | lesson | gap | The broker, the central part of MQTT, is never named, and CoAP is only one table column. This is too little for a question on MQTT and CoAP. |
| Lesson D11 | lesson | gap | The syllabus item 'mobile platforms and applications' is covered only by three kinds of app. No platform is named. |
| Lesson D12 | lesson | clarity | 'Short tokens' can be read as tokens with few characters, which would weaken security. A short lifetime is meant. |
| Lesson D12 | lesson | gap | REST constraints and API versioning are syllabus items, but neither is explained. The path /v1/ appears only in code. |
| Lesson E1 | lesson | gap | The SRS is named but its contents are not given, although a requirements question commonly asks for them. |
| Lesson E2 | lesson | gap | Coupling and cohesion are one-line definitions with no worked example, which is thin for a 10-mark answer. |
| Lesson E4 | lesson | gap | The formula defines neither units nor project types, and the constants stand only inside the code. The same holds for the weights of function points. |
| Lesson E4 | lesson | clarity | The scale of the ratings and the average weights used by the program are not stated. |
| Lesson E6 | lesson | gap | A data flow diagram is described by symbols and rules, but none is drawn. A question on DFDs normally asks for a context diagram and level 1. |
| Lesson E6 | lesson | gap | The five kinds are listed without a meaning, so a learner cannot write on them. |
| Lesson E7 | lesson | gap | TPS, MIS, DSS, EIS, ERP, CRM, SCM and KMS are used but never written out, and the first four are not defined. The syllabus asks for them by name. |
| Lesson F4 | lesson | gap | No VPN protocol is named, and the Wi-Fi part has no security standard, although both belong to the subtopic. |
| Lesson F5 | lesson | clarity | Lesson F1 reports a test in SQLite, and program d05 in lesson D2 runs on SQLite, so the sentence contradicts the material. |
| Lesson F8 | lesson | clarity | This is the meaning in one product family. In Spark, which the same lesson uses, 'sliding window' means a fixed length with overlap, called 'hopping' ... |
| Lesson G4 | lesson | gap | The syllabus lists 'suitable title', but the worked example shows no title and gives no way to test one. |
| Lesson G5 | lesson | gap | Tone and purpose is a syllabus item, but the word 'tone' appears only here. Nothing says how to find or name it. |
| Lesson E6 | lesson | gap | No tree was shown. |
| Lesson G6 | lesson | gap | The format of an office note was missing. |
| Lesson D1 | lesson | gap | A rule that starts on Jan 1, 2027 was missing. |
| P2-DES-0037 | second pass | clarity | prompt gave no access times |
| P2-DES-0043 | second pass | clarity | one result asked, two in the model |
| P2-DES-0058 | second pass | clarity | only POST needs the key |
| Lesson D1 | second pass | clarity | check of the IT Act points was overstated |

## Appendix D. Lesson depth before the corrections

| Subtopic | Rating | Reviewer's reason |
|---|---|---|
| P2-E02.05 Suitable title | thin | Only a length rule; no worked title or test. |
| P2-E03.01 Main idea | thin | Named as a type; no method or example. |
| P2-E03.02 Stated detail | thin | Mark the line and use own words; no example. |
| P2-E03.04 Vocabulary in context | thin | One line and one listed error; no example. |
| P2-E03.05 Tone and purpose | missing | The word tone appears once as a type; nothing says how to find tone or purpose. |
| P2-E04.03 Office memo and note | thin | Memo parts are listed; the office note is absent. |
| P2-E04.04 Report structure | thin | One line of parts for a short report; no example. |
| P2-E04.05 Formal email | thin | One line of parts; no example or email habits. |
| P2-T01.01 System and application software | thin | A2 has a one-line-per-class tree; no functions of system software or comparison table |
| P2-T01.05 Utility software and middleware | thin | Utilities and middleware appear only as names in a tree |
| P2-T02.02 Integer, floating point and character representation | thin | Integers and IEEE 754 are sound; character codes and special values are absent |
| P2-T02.03 Boolean algebra and logic gates | thin | Laws and adders in short tables; no truth tables, gate table or simplification example |
| P2-T02.04 Input, output and storage devices | missing | Devices appear only as boxes in one diagram |
| P2-T02.05 Memory units and capacity calculation | thin | Capacity and chip formulas without a worked capacity example or a unit table |
| P2-T03.03 Sequential, indexed and hashed files | thin | Comparison table and a worked index; hashed files get one table row, with no buckets, overflow or dynamic hashing |
| P2-T03.06 Python: core types, functions, modules | thin | Core types and functions are good; writing and importing modules is not explained |
| P2-T04.01 SDLC phases | thin | One line of phase names in E6; no work or result for each phase (E1 covers models). |
| P2-T04.02 Feasibility study | thin | Payback, NPV and IRR are worked, but the five kinds of feasibility are only named. |
| P2-T04.03 Requirement gathering | thin | Six methods with a two-word use each; no strengths, limits or steps. |
| P2-T04.04 Data flow diagrams and data dictionary | thin | Symbols, rules and dictionary notation are correct, but no DFD is drawn. |
| P2-T04.05 Decision tables and trees | thin | The decision table is worked and checked in code only; the tree has one line and no drawing. |
| P2-T04.07 Changeover methods and post-implementation review | thin | Four methods with risk and cost only; the review has one sentence. |
| P2-T06.02 Transmission media and multiplexing | thin | Media table is usable; multiplexing is a single sentence |
| P2-T06.07 DNS, HTTP, SMTP and DHCP | thin | Port table and DNS record list; no DNS resolution steps, HTTP exchange or mail path |
| P2-T06.08 Wireless networks and VPN | thin | Three short points; no Wi-Fi standards, architecture or VPN types |
| P2-T07.02 Addressing modes; RISC and CISC | thin | Addressing modes are good; RISC and CISC have two sentences |
| P2-T07.05 I/O, interrupts and DMA | thin | One three-row table; no interrupt handling steps, vectoring, priority or DMA modes |
| P2-T07.06 Multiprocessors | thin | Flynn table and one line each on UMA, NUMA and MESI |
| P2-T07.08 Client-server, peer-to-peer and data center designs | thin | Leaf and spine is covered; client-server and peer-to-peer have two sentences |
| P2-T08.02 Encapsulation and abstraction | thin | One table row each and one trap; no code that shows protected data |
| P2-T08.04 UML diagrams | thin | Class diagram only in this file; no use case, sequence, activity or state diagram |
| P2-T09.08 Backup, recovery and administration | thin | Log recovery only; no backup types, point-in-time recovery or administrator duties |
| P2-T09.09 MySQL, Oracle and SQL Server basics | thin | One syntax comparison table; no architecture, features or procedures |
| P2-T10.02 Requirements engineering | thin | The process and qualities are listed, but SRS contents and change handling are missing. |
| P2-T10.03 Design, coupling and cohesion | thin | Both scales are complete and in order, but have one-line meanings and no example. |
| P2-T10.06 Quality and configuration management | thin | QA against QC and CMMI are listed; quality attributes and change control steps are not explained. |
| P2-T10.07 Maintenance and DevOps | thin | Four kinds of maintenance and DevOps in single lines; no pipeline or example. |
| P2-T11.03 Synchronization | thin | Conditions and semaphores are named but not defined; two classic problems are only named |
| P2-T11.06 File systems, including mounting | thin | Allocation and inode are covered; mounting has one sentence, and directories and protection are brief or absent |
| P2-T11.08 UNIX and Linux basics | thin | Five-row command table and permissions; no architecture, shell script or pipes |
| P2-T12.02 TPS, MIS, DSS and EIS | thin | The abbreviations are never written out or defined. |
| P2-T12.03 ERP, CRM and SCM | thin | One line each; no modules, benefits or risks. |
| P2-T12.04 MIS planning and development | thin | Two lines of steps and names of methods; stages of growth and success factors are not explained. |
| P2-T12.05 IT governance | thin | Four lines name frameworks without principles, structures or an example. |
| P2-T12.06 MIS in a development bank | thin | ENSURE and a list of examples; no layout of an MIS for a development bank. |
| P2-T13.02 MQTT and CoAP | thin | Delivery levels are shown well, but the broker is not named and CoAP is one table column. |
| P2-T13.03 Edge and cloud processing | thin | One sentence on edge, fog and cloud, and one filter example; no comparison. |
| P2-T13.05 Cellular generations | thin | One phrase for each generation, without technologies or speeds. |
| P2-T13.06 Mobile platforms and applications | thin | Three kinds of app are compared; no platform is named. |
| P2-T14.01 Asymptotic notation | thin | One sentence of definition and a cost table; no formal definition or proof |
| P2-T14.02 Recurrences | thin | Master theorem and solution table; no worked recurrence, recursion tree or substitution |
| P2-T14.05 Greedy methods | thin | Comparison table and one counterexample; Huffman, activity selection and fractional knapsack are only named |
| P2-T14.08 P, NP and NP-complete | thin | Four one-line definitions; no reduction and no named NP-complete problem |
| P2-T15.05 Neural network basics | thin | Four kinds of network and one training line; no activation functions or derivation. |
| P2-T15.08 Uses in banking and agriculture | thin | Uses are one sentence in D9 plus examples; no worked case with data, decision and control. |
| P2-T16.05 Malware and attack types | thin | Ten attacks with a first defence, but few kinds of malware and no stages of an attack. |
| P2-T16.06 Firewalls, IDS and IPS | thin | Two lines and a drawing; no types of firewall or detection method. |
| P2-T16.07 Application security | thin | Three web attacks with one word of defence and one example; no secure development or test methods. |
| P2-T16.08 Risk, audit and incident response | thin | Risk sums and response steps are given, but audit is absent. |
| P2-T17.01 Characteristics of big data | thin | Two sentences that list the characteristics without explanation or examples |
| P2-T17.02 Distributed storage | thin | HDFS diagram and three facts; no read or write path, failure handling or rack placement |
| P2-T17.04 NoSQL types and CAP theorem | thin | Type table is useful; CAP and quorum have two sentences and BASE is absent |
| P2-T18.04 Data quality and preparation | missing | Only the min-max formula; no quality dimensions, missing values or cleaning steps |
| P2-T18.05 Descriptive, predictive and prescriptive analytics | thin | One question for each type; no examples or methods |
| P2-T18.06 Data mining techniques | thin | Techniques listed in one sentence with measures; no algorithm is explained |
| P2-T19.02 Dashboards and KPIs | thin | One-line definitions; no layout, KPI design or example |
| P2-T19.04 Drill-down and filters | thin | One line each for filter, drill-down and drill-through |
| P2-T19.06 Accessibility | thin | One sentence on color; nothing on contrast, text alternatives or keyboard use |
| P2-T20.01 Warehouse architecture | thin | One-line flow and four feature names; no layer descriptions or design approaches |
| P2-T20.02 ETL and ELT | thin | One sentence of difference; no steps, comparison or example |
| P2-T21.01 REST and SOAP | thin | A four-column table; REST constraints and the SOAP envelope are not explained. |
| P2-T21.03 JSON and XML | thin | One record in both formats and a check; no comparison of strengths or of schemas. |
| P2-T21.05 Gateways, versioning and rate limits | thin | The token bucket is worked, but versioning is not explained and the gateway has one line. |
| P2-T21.07 Open banking and system integration | thin | A flow and three one-line systems; no roles, consent steps or patterns of integration. |
| P2-T22.01 Information technology law in India | missing | D1 does not mention the Information Technology Act; D4 has one sentence on certifying authorities. |
| P2-T22.02 Personal data protection law | thin | One table row; the rights, duties, roles and children's data are not explained. |
| P2-T22.04 RBI guidance on IT and cyber risk | thin | Seven points for commercial banks; the Directions for NABARD's own group are named and not described. |
| P2-T22.05 Government digital programs for agriculture and rural finance | thin | Five NABARD projects in one line each; no wider government programs. |
| P2-T22.06 New technology in banking | thin | Only the AI report, post-quantum standards and digital rupee are named, without explanation. |
