# Domain 4: Test Analysis and Design (28%)

The heaviest chapter: 11 of the 40 questions, and the one with most of the K3 (apply) objectives. Equivalence partitioning, boundary value analysis, decision tables, state transitions and ATDD are tested as worked problems with an exact answer, so practise the counting rules until they are automatic. The rest is K2 understanding: telling the three technique categories apart, what statement and branch coverage do and don't guarantee, the experience-based techniques, and user stories with acceptance criteria.

## 4.1 Test Techniques Overview

- A **test technique** is a systematic way to decide **what to test** (it supports test **analysis**: test conditions) and **how to test** (it supports test **design**: test cases).
- Techniques exist because exhaustive testing is impossible. They derive a **relatively small but sufficient** set of test cases.
- During analysis and design they help define **test conditions**, identify **coverage items** and identify **test data**.

| Category         | Alias               | Tests derived from                  | Techniques in the syllabus                                      |
| ---------------- | ------------------- | ----------------------------------- | --------------------------------------------------------------- |
| Black-box        | Specification-based | Specified behaviour, no look inside | Equivalence partitioning, BVA, decision table, state transition |
| White-box        | Structure-based     | Internal structure and processing   | Statement testing, branch testing                               |
| Experience-based | –                   | Testers' knowledge and experience   | Error guessing, exploratory, checklist-based                    |

| Question                                  | Black-box                         | White-box                          | Experience-based                         |
| ----------------------------------------- | --------------------------------- | ---------------------------------- | ---------------------------------------- |
| Earliest you can create tests             | Once the spec exists, before code | Only after design or code exists   | Largely while testing the running object |
| Implementation changes, behaviour doesn't | Tests stay useful                 | Tests need revision                | Tester adapts                            |
| Required behaviour changes                | Tests added or revised            | Follow the code that implements it | Tester adapts                            |
| Depends on tester skill                   | Lower                             | Lower                              | **High**                                 |
| Defined coverage items                    | Yes (from spec)                   | Yes (from code)                    | Less formal; harder to measure           |

- Experience-based techniques are **complementary**. They find defects the systematic ones miss, and they don't replace them.
- **Collaboration-based approaches** (user stories, acceptance criteria, ATDD) are **not a fourth technique category**. They focus on **avoiding** defects, while the three categories focus on **detecting** them.
- Static/dynamic, functional/non-functional and risk-based are not technique categories either.
- **Traps:**
  - Decision table testing is **black-box**: its "decisions" are business rules in the spec. Branch testing uses the code's decisions and is white-box.
  - Checklist-based testing looks systematic but is **experience-based**.
  - Don't reverse the aliases.

📖 Full lesson: [ISTQB CTFL Test Techniques Overview: Black-box vs White-box vs Experience-based](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-techniques-overview/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 4.2 Black-box Test Techniques

All four techniques are **K3**. Coverage is always **items exercised ÷ items identified × 100%**. A pass rate is a result, not coverage.

| Technique        | Coverage items                               | Best at finding                                             |
| ---------------- | -------------------------------------------- | ----------------------------------------------------------- |
| EP               | Partitions (valid and invalid)               | A whole class of values handled wrongly                     |
| BVA              | Boundary values (+ neighbours)               | Misplaced or miscoded boundaries (`<` vs `<=`)              |
| Decision table   | Feasible columns (rules)                     | Missing, wrong or contradictory business rules              |
| State transition | States / valid transitions / all transitions | Wrong behaviour in event sequences; invalid events accepted |

**Equivalence partitioning (EP)**

- Partitions group values the test object should **process the same way**. One value represents its whole partition.
- Partitions can exist for any data element: inputs, outputs, configuration, internal values, time-related values and interface parameters.
- Partitions can be continuous or discrete, ordered or unordered, finite or infinite.
- Partitions **must not overlap** and **must be non-empty**. A single-value partition is still a partition.
- A **valid** partition holds values to process. An **invalid** partition holds values to ignore or reject. Teams define this differently, so state your interpretation and apply it consistently.
- **100% EP coverage** = every partition, valid **and** invalid, exercised at least once. For one input, the minimum number of tests equals the number of partitions.
  - Example: whole numbers 1–50 accepted → <1, 1–50, >50 → **3** tests.
  - If 1–9 and 10–50 are processed differently, they are separate valid partitions, which makes **4**.
  - A separate rule for non-numeric input adds one more, unordered, invalid partition.
- **Each Choice coverage** (several sets of partitions): every partition of every set is exercised at least once, and combinations are ignored. The minimum is the **size of the largest set**.
  - Example: sets of 3, 4 and 2 partitions → **4** tests.
  - With existing tests, the additional tests needed = the largest number of still-missing partitions in any one set.

**Boundary value analysis (BVA)**

- Applies **only to ordered partitions**. A partition's minimum and maximum are its boundary values. Unordered categories (payment method, country) have no boundaries.
- Neighbours are **one step away in the specified precision**. That is 1 for integers and 0.01 for two-decimal amounts (a 2.00–9.99 range has outside neighbours 1.99 and 10.00).

| Variant     | Items per boundary value                                           | Integers 1–100 valid  |
| ----------- | ------------------------------------------------------------------ | --------------------- |
| 2-value BVA | The boundary + its closest neighbour in the **adjacent** partition | 0, 1, 100, 101        |
| 3-value BVA | The boundary + **both** neighbours                                 | 0, 1, 2, 99, 100, 101 |

- **3-value BVA is more rigorous.** If the spec says `x <= 100` but the code says `x == 100`, the 2-value tests (100, 101) both pass. The 3-value test at 99 exposes the defect.
- BVA coverage = boundary items exercised ÷ items identified, for the chosen variant. A value deep inside a partition adds EP coverage but no BVA coverage.
- **EP + 2-value BVA together:** count the distinct boundary values, then add one test for each partition with no boundary (an unordered "not a number" partition, for example).

**Decision table testing**

- Conditions and actions are rows. Each **column is a rule**: one combination of conditions plus the actions it triggers.

| Entry | Meaning                   |
| ----- | ------------------------- |
| T / F | Condition true / false    |
| –     | Irrelevant to the outcome |
| N/A   | Infeasible combination    |
| X     | Action occurs             |
| Blank | Action does not occur     |

- **Limited-entry** tables use T/F. **Extended-entry** tables allow multiple values (ranges, partitions).
- A full limited-entry table has **2ⁿ** columns for n conditions. 100% coverage = every **feasible** column.
  - Example: 3 conditions → 8 columns. With 2 infeasible → **6** tests.
- **Minimising:** delete infeasible columns, and merge columns where a condition doesn't change the outcome (it gets a dash).
- **Strength:** systematic, finds overlooked combinations, exposes gaps or contradictions in requirements.
- **Weakness:** the number of rules grows **exponentially**. Use a minimised table or select rules by risk.

**State transition testing**

- A state diagram shows states and **valid** transitions. A transition is triggered by an **event**, may have a **guard**, is instantaneous and may cause an **action**. Labels read `event [guard] / action`.
- A **state table** has rows = states and columns = events (plus guards). Cells hold the target state and action. **Empty cells are invalid transitions**, so the table is the source for all-transitions coverage.
- One test case is a sequence of events, and usually covers several transitions.

| Criterion                    | Coverage items                                           | Strength                                                                  |
| ---------------------------- | -------------------------------------------------------- | ------------------------------------------------------------------------- |
| All states                   | States                                                   | Weakest                                                                   |
| Valid transitions (0-switch) | Valid transitions                                        | Most widely used; 100% ⇒ 100% all states                                  |
| All transitions              | Every cell: valid ones exercised, invalid ones attempted | 100% ⇒ both others; **minimum for mission- and safety-critical software** |

- Example: 4 states × 3 events = 12 cells, 6 of them valid. Exercising all 6 valid transitions and attempting 3 invalid ones gives 9/12 = **75%** all-transitions coverage and 100% valid-transitions coverage.
- **One invalid transition per test case.** This avoids **defect masking**, where one defect hides another.
- **Minimum tests:** if every test ends at a final state, the number of different transitions into final states is a lower bound for valid-transitions coverage. Loops let one test pick up many transitions.

📖 Full lesson: [ISTQB CTFL Black-box Test Techniques: Equivalence Partitioning, Boundary Value Analysis, Decision Tables and State Transitions](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-black-box-test-techniques/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 4.3 White-box Test Techniques

- Both techniques reason over a **control flow graph**: nodes are statements, arrows are transfers of control.

| Technique | Coverage item                               | Measure                             |
| --------- | ------------------------------------------- | ----------------------------------- |
| Statement | Executable statements                       | Exercised ÷ total executable × 100% |
| Branch    | Branches: **conditional and unconditional** | Exercised ÷ total branches × 100%   |

- **Count across the whole suite, each item once.** Example: 50 executable statements, the suite covers 35. A new test runs 12, of which 5 were already covered, so 35 + 7 = 42 → **84%**. Don't add the raw counts.
- **100% statement coverage guarantees** that every executable statement ran at least once, so a defective statement was executed and _may_ have failed. It does **not** guarantee:
  - detection of **data-dependent** defects (a calculation wrong only for negative values)
  - that every decision outcome was taken. The false side of an IF with no ELSE has no statements and can be skipped.
- **A branch** is a transfer of control between two nodes. It is not a statement, condition or path.
  - **Conditional branches:** IF true and false (ELSE or not), every CASE value **including default**, loop continue and exit.
  - **Unconditional branches** count too.
- **100% branch coverage** = every outcome of every decision taken. It does **not** require every combination of conditions inside a decision; that belongs to more rigorous techniques outside Foundation.
- **Branch coverage subsumes statement coverage.** 100% branch with <100% statement is **impossible** and signals a reporting error. The reverse (100% statement, <100% branch) is normal.
- **Full branch coverage can still miss path-specific defects** (a fault only on one combination of outcomes) and data-dependent defects. Path counts grow multiplicatively, so path coverage is not the Foundation goal.

| Code shape                                      | Min. for 100% statement | Min. for 100% branch    |
| ----------------------------------------------- | ----------------------- | ----------------------- |
| One IF, no ELSE                                 | 1                       | 2                       |
| IF/ELSE                                         | 2                       | 2                       |
| CASE with 3 values + DEFAULT, statement in each | 4                       | 4                       |
| Two independent IF/ELSEs in sequence            | 2                       | 2 (not 4: that's paths) |
| Loop followed by an IF without ELSE             | 1                       | 2                       |

- Rule: the branch minimum is never smaller than the statement minimum. For independent sequential decisions it is the largest number of outcomes of any single decision. Nested decisions need more.
- **Value of white-box testing:**
  - The whole implementation is considered, so it works even when specs are vague, outdated or incomplete.
  - It gives an **objective measure of code coverage**, which black-box testing alone can't. It shows what was missed and guides new tests.
  - It can be used **statically**: dry runs of code, pseudocode, or code not yet executable.
  - **Weakness:** a requirement that was never implemented has no statements or branches, so **defects of omission** can be missed. Black-box tests catch those.

📖 Full lesson: [ISTQB CTFL White-box Test Techniques: Statement Coverage, Branch Coverage and the Value of White-box Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-white-box-statement-branch-coverage/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 4.4 Experience-based Test Techniques

- **Error guessing** anticipates errors, defects and failures from the tester's knowledge of:
  - how the application worked in the past
  - the errors developers tend to make and the defects they cause
  - failures in other, similar applications
- **Error categories:**

| Category    | Examples                                            |
| ----------- | --------------------------------------------------- |
| Input       | Correct input rejected; parameters wrong or missing |
| Output      | Wrong format; wrong result                          |
| Logic       | Missing cases; wrong operator                       |
| Computation | Incorrect operand; wrong computation                |
| Interfaces  | Parameter mismatch; incompatible types              |
| Data        | Incorrect initialisation; wrong type                |

- **Fault attack** = methodical error guessing in two steps: (1) create or acquire a **list of possible errors, defects and failures** from experience, defect and failure data, and common knowledge, then (2) design tests to identify, expose or cause them.
- **Exploratory testing:** tests are **designed, executed and evaluated at the same time** while learning about the test object. Its purposes are to learn more, explore more deeply, and create tests for untested areas.
  - **Session-based testing** adds structure:
    - a **time-box**
    - a **test charter** (session objectives, which act as high-level test conditions)
    - coverage items identified and exercised during the session
    - **session sheets** recording steps and discoveries
    - a **debriefing** with interested stakeholders afterwards
  - It is most useful with **few or inadequate specifications** or **significant time pressure**, and to complement formal techniques.
  - It is more effective with experienced, domain-aware, analytical, curious and creative testers.
  - It can incorporate other techniques (BVA or error guessing inside a session) and remains exploratory.
- **Checklist-based testing:** design, implement and execute tests to cover the **test conditions on a checklist**. Checklists come from experience, from knowledge of what matters to users, and from why software fails.
  - Items are often **questions**, each checkable **separately and directly**. They can cover functional and non-functional conditions (usability heuristics, accessibility).
  - **Leave out:** items that can be checked automatically, items better suited as entry or exit criteria, and items too general ("Is it user-friendly?").
  - Checklists **wear out** as developers learn. Add items for new high-severity defects, update from defect analysis, and don't let the list grow too long.
  - **Specific items** give less variability and more repeatability but potentially lower coverage. **High-level items** give more variability and potentially greater coverage but lower repeatability.
- **Traps:**
  - A fault-attack list holds **defects and failures to target**. A checklist holds **test conditions to cover**.
  - Session-based exploratory testing is structured but still not scripted.

📖 Full lesson: [ISTQB CTFL Experience-based Test Techniques: Error Guessing, Exploratory and Checklist-based Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-experience-based-test-techniques/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 4.5 Collaboration-based Test Approaches

- The aim is **defect avoidance** through collaboration among business reps, developers and testers.
- **User story 3 Cs:**
  - **Card**: the medium (index card, board entry).
  - **Conversation**: how the software will be used; documented or verbal.
  - **Confirmation**: the **acceptance criteria**.
- **Template:** _As a [role], I want [goal], so that [business value for the role]._ A story without the "so that" part is incomplete.
- **Collaborative writing** gives a shared vision. Business brings value, development brings feasibility and effort, testing brings how it will be checked. Brainstorming and mind mapping help.
- **INVEST:** Independent, Negotiable, Valuable, Estimable, Small, **Testable**.
- **If stakeholders can't say how to test a story,** there are three possible reasons: the story isn't clear, it isn't valuable to them, or they need help with testing.
- **Acceptance criteria** are the conditions an implementation must meet to be accepted. They act as test conditions and usually come out of the conversation. They are used to:
  - define the story's **scope**
  - reach **consensus**
  - describe **positive and negative** scenarios
  - serve as the basis for acceptance testing
  - allow accurate planning and estimation
- Acceptance criteria don't dictate implementation, and they don't record defects.

| Format            | Looks like                                                 |
| ----------------- | ---------------------------------------------------------- |
| Scenario-oriented | Given/When/Then (BDD)                                      |
| Rule-oriented     | Bullet verification list, **or** an input→output table     |
| Other             | Any custom format that is **well-defined and unambiguous** |

- **ATDD:**
  1. **Specification workshop** first: the team analyses the story and writes its criteria, resolving ambiguities and defects.
  2. **Create test cases** before coding, by the whole team or by a tester. They are written in natural language with preconditions, inputs and postconditions, and act as examples.
  3. Implementation follows. Automated ATDD tests become **executable requirements**.
- **Order:** positive tests → negative tests → non-functional tests.
- **Coverage rules:** cover **all characteristics** of the story, go **nothing beyond** it, and **don't duplicate** a characteristic.
- Black-box techniques (EP, BVA) can be applied inside ATDD. An inclusive threshold such as "18 or older" puts 18 in the allowed partition, so the 2-value boundary tests are 17 and 18.
- A good ATDD test would **fail if its rule were missing**. A test that passes either way proves nothing.
- **Traps:**
  - A tabulated input-output mapping is rule-oriented, not "other".
  - The specification workshop comes before any test case.
  - ATDD tests are not unit-level code tests (that's TDD).

📖 Full lesson: [ISTQB CTFL Collaboration-based Test Approaches: User Stories, Acceptance Criteria and ATDD](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-user-stories-acceptance-criteria-atdd/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

[← Back to the study guide](../README.md)
