# Domain 2: Testing Throughout the Software Development Lifecycle (15%)

Six of the 40 questions. This chapter is about where testing sits as software moves from idea to retirement: how the lifecycle model changes testing, the test-first practices, DevOps and shift left, the five test levels against the four test types, and maintenance testing of live systems. Most items describe a test or a situation and ask which level, type, practice or trigger it is.

## 2.1 Testing in the Context of a Software Development Lifecycle (SDLC)

- The chosen SDLC changes **how testing is organised**, not what testing is. It affects:
  - the scope and timing of test activities (levels and types)
  - the level of detail of test documentation
  - the choice of techniques and approach
  - the extent of test automation
  - the tester's role and responsibilities
- **Model families:** sequential (waterfall, V-model), iterative (spiral, prototyping), incremental (Unified Process). Methods and practices layered on top include Scrum, Kanban, Lean IT, XP, ATDD, BDD, DDD, FDD and TDD.

| Family                  | How testing fits                                                                                                 |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
| Sequential              | Early phases: requirement reviews, test analysis and design. **Dynamic** testing waits for code                  |
| Iterative / incremental | Static and dynamic testing at all levels in **every iteration**; fast feedback; extensive **regression** testing |
| Agile                   | Lightweight documentation, extensive automation for regression, manual testing mostly **experience-based**       |

- **Good practices for any SDLC:**
  1. Every development activity has a corresponding test activity.
  2. Each test level has specific, different objectives, so testing is comprehensive without redundancy.
  3. Test analysis and design for a level start **during the matching development phase**. In a V-model, system test design starts while the system requirements are being written.
  4. Testers review work products **as soon as drafts exist**.
- **Test-first approaches** define tests before code. All three implement early testing and shift left, and their tests can persist as automated tests.

| Approach | Tests come from                       | Form                                                      |
| -------- | ------------------------------------- | --------------------------------------------------------- |
| TDD      | Test cases direct the coding          | Write a test → just enough code → refactor tests and code |
| ATDD     | Acceptance criteria, in system design | Acceptance tests written before that part is built        |
| BDD      | Desired behaviour in natural language | Given/When/Then, then translated to executable tests      |

- **DevOps:** development (including testing) and operations work toward shared goals. It needs a cultural shift and uses CI/CD in a delivery pipeline.
  - **Benefits:** fast feedback on code quality and regressions, and shift left through CI (code arrives with component tests and static analysis). Automated CI/CD gives stable environments. There is more focus on non-functional characteristics, less repetitive manual testing, and lower regression risk thanks to large automated suites.
  - **Risks and challenges:** the pipeline must be defined and established, CI/CD tools introduced and maintained, and test automation needs resources and can be hard to establish and maintain.
  - **Manual testing from the user's perspective is still needed.**
- **Shift left:** testing earlier in the SDLC, **without neglecting later testing**. Practices:
  - reviewing the specification from a testing perspective (finds ambiguity, incompleteness, inconsistency)
  - writing test cases before the code, and running code in a test harness during implementation
  - CI, and ideally CD, with automated component tests on each submission
  - static analysis before dynamic testing, or as part of an automated process
  - non-functional testing from component level where possible
- **Shift-left cost:** it may mean extra training, effort or cost **early**, with savings expected **later**. Stakeholders must buy in.
- **Retrospectives** (post-project meetings):
  - Held at the end of an iteration or project, at a release milestone, or when needed. Testers, developers, architects, the product owner and business analysts all take part.
  - They ask three questions: what to keep, what to improve, and how to do both.
  - Results are recorded, **normally in the test completion report**, and must be **followed up**.
  - **Benefits:** test effectiveness and efficiency, testware quality, team bonding and learning, test basis quality, and better dev–test cooperation.
- **Traps:**
  - "Sequential means no testing until the code is done" is false; static testing and test design start immediately.
  - Given/When/Then → BDD (also the scenario-oriented acceptance criteria format).
  - Stale test data is a testware problem. Missing non-functional requirements are a test basis problem.

📖 Full lesson: [ISTQB CTFL Testing in the SDLC: Lifecycle Models, TDD/ATDD/BDD, DevOps, Shift Left and Retrospectives](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-testing-in-the-sdlc-devops-shift-left/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 2.2 Test Levels and Test Types

- A **test level** is a group of test activities organised and managed together. Each level is an instance of the same test process.
- Levels are distinguished by **test object, test objectives, test basis, defects and failures, and approach and responsibilities**. Quality characteristics do **not** distinguish levels; they belong to test types.
- In sequential models one level's exit criteria often feed the next level's entry criteria. In iterative models, levels can overlap.

| Level                 | Test object                                     | Typical basis                                                 | Usually by                                  |
| --------------------- | ----------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------- |
| Component (unit)      | One component in isolation                      | Detailed design, code, component specs                        | Developers, in their own environment        |
| Component integration | Interfaces between components in one system     | Software/system design, internal interface specs              | Often developers                            |
| System                | Whole system, end to end                        | System requirements, use cases                                | Often an independent test team              |
| System integration    | Interfaces with other systems/external services | Agreed interface specifications                               | Testers, in an operational-like environment |
| Acceptance            | The system as it will be deployed and used      | Business processes, user requirements, contracts, regulations | Ideally intended users (ops staff for OAT)  |

- **Component testing** needs harnesses, unit test frameworks and stubs or other test doubles.
- **Component integration testing** depends on the **integration strategy**: bottom-up (with drivers), top-down (with stubs) or big-bang (interface failures are hard to localise).
- **System testing** covers end-to-end functional and non-functional testing. Some characteristics, such as usability, are best tested on the complete system.
- **System integration testing** needs environments close to operations.
- **Acceptance testing** is about **validation** and readiness for deployment:

| Form        | Checks                                                                                                                  |
| ----------- | ----------------------------------------------------------------------------------------------------------------------- |
| UAT         | Users can do their tasks and business processes                                                                         |
| OAT         | Operations can run it: install, backup/restore, disaster recovery, user management, maintenance, data loading/migration |
| Contractual | Acceptance criteria in a contract                                                                                       |
| Regulatory  | Government, legal or safety regulations                                                                                 |
| Alpha       | Pre-release, at the **developer's** site                                                                                |
| Beta        | Pre-release, at the users' **own** locations                                                                            |

- **Test types:** functional, non-functional, black-box and white-box.
  - **Functional** = what the system does. It checks functional **completeness, correctness and appropriateness**.
  - **Non-functional** = how well it does it. It covers the ISO/IEC 25010 characteristics: performance efficiency, compatibility, usability, reliability, security, maintainability and portability. (The 2023 revision renames usability to interaction capability and portability to flexibility, and adds safety.)
    - It should **start early** (reviews, component tests), because late non-functional defects threaten the project.
    - It is often **derived from functional tests** with a constraint added.
    - It may need special environments, such as a usability lab.
  - **Black-box** tests come from external specifications and check behaviour. **White-box** tests come from internal structure (code, architecture, workflows, data flows) and aim at coverage. "Structure" is wider than code.
- **Every test type applies at every test level.** Level and type are independent dimensions.
- **Confirmation vs regression:**

|          | Confirmation testing                                                                              | Regression testing                                                   |
| -------- | ------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Question | Is the original defect gone?                                                                      | Did the change break anything else?                                  |
| Trigger  | A defect fix                                                                                      | Any change: fix, new code, **environment change**                    |
| Scope    | The fixed defect and its changed code                                                             | Same component, other components, **connected systems**, environment |
| Tests    | Previously failed tests, new tests for the change, or (short of time) just the reproduction steps | A suite sized by **impact analysis**                                 |

- Regression suites grow with every release and run many times, so they are a strong **automation** candidate from early on. Include them in CI.
- **Traps:**
  - An OS or database upgrade with unchanged code needs **regression** testing; there is no defect to confirm.
  - A fix that passed confirmation testing still needs regression testing.
  - "Acceptance = the non-functional level" is false; both system and acceptance testing can include non-functional testing.

📖 Full lesson: [ISTQB CTFL Test Levels, Test Types, and Confirmation vs Regression Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-levels-and-test-types/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 2.3 Maintenance Testing

- **Maintenance testing** tests **changes to an operational system** (in production) or to its environment, including its retirement. Testing an unreleased product late in the project is **not** maintenance testing.
- **Categories by reason for the change** (ISO/IEC 14764):

| Category                  | Reason                                                |
| ------------------------- | ----------------------------------------------------- |
| Corrective                | Fix a defect in the live system                       |
| Adaptive                  | Keep working in a **changed environment**             |
| Improving performance     | Faster, or fewer resources used                       |
| Improving maintainability | Make future change easier (behaviour often unchanged) |

- The reason decides the category, not the size or urgency of the change. A browser dropping a feature the app relied on is not a defect, so the rework is **adaptive**.
- **Delivery:** planned (release-based) or unplanned (**hot fixes**). Delivery speed is independent of the category; a corrective change can go either way.
- **Impact analysis** shows which parts and connected systems a change could affect. It can be done **before the change** to help decide whether to make it at all. If the change goes ahead, the same result sizes the regression scope.
- **Testing a production change evaluates two things:** whether the change was implemented successfully, and whether **regressions** appeared in the unchanged parts (usually most of the system).
- **Scope depends on three factors:** the degree of risk of the change, the size of the existing system and the size of the change. They combine: a small change in high-risk logic can still need wide testing.
- **Triggers:**

| Trigger                                             | Examples                                                     | Tests                                                                                                           |
| --------------------------------------------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| Modification                                        | Planned enhancements, corrective changes, hot fixes          | Changed software plus regression                                                                                |
| Upgrade or migration of the operational environment | Platform moves, infrastructure or platform software upgrades | New environment and changed software; **data conversion** when data from **another application** is migrated in |
| Retirement                                          | End of life, decommissioning                                 | **Data archiving** (long retention); **restore and retrieval** procedures                                       |

- A hardware or platform change with no new features is still a maintenance trigger.
- Retirement often comes with migration. Data moving into the receiving system is a migration concern; data kept but not moved is a retirement concern.
- **Traps:**
  - Hot fixes and corrective changes are **modifications**, not a separate trigger.
  - Urgency is not one of the three scope factors.
  - Impact analysis is not only a post-change activity.

📖 Full lesson: [Maintenance Testing in CTFL: Categories, Triggers and Scope](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-maintenance-testing/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

[← Back to the study guide](../README.md)
