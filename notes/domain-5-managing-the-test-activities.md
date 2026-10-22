# Domain 5: Managing the Test Activities (22%)

Nine of the 40 questions. This chapter is the test manager's view: what goes in a test plan, entry and exit criteria, estimation and prioritization (with arithmetic), the test pyramid and quadrants, risk, monitoring and reporting, configuration management, and defect reports. Three objectives are K3, so expect a three-point estimate, an execution order and a defect-report review with every value given in the stem.

## 5.1 Test Planning

- A **test plan** documents the **means and schedule** for achieving the test objectives. It is forward-looking. It helps ensure the test activities meet the established criteria, communicates with the team and stakeholders, and shows adherence to (or justified deviation from) the **test policy and test strategy**.
- Planning also makes testers think ahead about risks, schedules, people, tools, costs and effort. The plan is refined as monitoring feedback arrives.
- **Typical content:**
  - context of testing (scope, objectives, constraints, test basis)
  - assumptions and constraints
  - stakeholders (roles, responsibilities, hiring and training needs)
  - communication (forms, frequency, templates)
  - **risk register** (product and project risks)
  - **test approach**
  - budget and schedule
- **The test approach contains:**
  - test levels and types
  - test techniques
  - test deliverables
  - entry and exit criteria
  - independence of testing
  - metrics
  - test data and environment requirements
  - deviations from policy or strategy
- A plan does **not** contain individual test inputs, expected results or steps. Those are testware from design and implementation.
- **Tester in release vs iteration planning:**

| Release planning (product backlog, whole release) | Iteration planning (iteration backlog)                                              |
| ------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Write testable stories and acceptance criteria    | Detailed risk analysis of stories                                                   |
| Project and quality risk analyses                 | Determine story **testability**                                                     |
| Estimate test effort for stories                  | Break stories into tasks (especially testing tasks)                                 |
| Determine the test approach; plan release testing | Estimate effort for all testing tasks; refine functional and non-functional aspects |

|            | Entry criteria                                                                                                                                                                           | Exit criteria                                                                                                                                                                        |
| ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Question   | Can we start?                                                                                                                                                                            | Are we done?                                                                                                                                                                         |
| Examples   | Resources available (people, tools, environments, data, budget, time); testware available (test basis, testable requirements, stories, test cases); initial quality (smoke tests passed) | Thoroughness (coverage, unresolved defects, defect density, failed tests); completion (planned tests run, static testing done, all defects reported, all regression tests automated) |
| Agile name | **Definition of Ready**                                                                                                                                                                  | **Definition of Done**                                                                                                                                                               |

- Skipping entry criteria makes the activity more difficult, time-consuming, costly and risky.
- **Running out of time or budget** is a valid exit criterion **only if stakeholders have reviewed and accepted the risk** of going live without more testing.
- **Estimation:** estimates rest on assumptions and carry error. Small tasks estimate better than large ones, so decompose.

| Technique       | Type          | Data                                                                                                   |
| --------------- | ------------- | ------------------------------------------------------------------------------------------------------ |
| Ratios          | Metrics-based | The **organisation's own** past similar projects                                                       |
| Extrapolation   | Metrics-based | Early data from the **current** project (suits iterative SDLCs)                                        |
| Wideband Delphi | Expert-based  | Experts estimate alone, discuss outliers, re-estimate until consensus. **Planning Poker** is a variant |
| Three-point     | Expert-based  | Optimistic (a), most likely (m), pessimistic (b)                                                       |

- **Formulas:**
  - Ratio: test effort = dev effort × T/D. Example: 5:1 dev-to-test with 800 person-days of dev → **160**.
  - Three-point: **E = (a + 4m + b) / 6** and **SD = (b − a) / 6**. Example: a = 5, m = 8, b = 17 → E = 54/6 = 9, SD = 12/6 = 2 → **9 ± 2**.
- **Prioritization:**
  - **Risk-based**: order by risk analysis results.
  - **Coverage-based**: highest coverage first. In the **additional-coverage** variant, each next test is the one adding the most _new_ coverage.
  - **Requirements-based**: order by the priorities stakeholders set for the traced requirements.
- **Overrides:**
  - If a high-priority test **depends** on a lower-priority one, the dependency runs first.
  - **Resource windows** (a lab, a specialist) can fix a test's slot.
  - Fill everything else by priority.
- **Test pyramid:** the bottom has many small, isolated, fast tests; the top has few complex, end-to-end, slow tests. Layers vary (unit/service/UI, or unit/integration/end-to-end). It guides automation and effort allocation.
- **Testing quadrants** (Brian Marick; Agile):

| Quadrant | Orientation                              | Tests                                                                            |
| -------- | ---------------------------------------- | -------------------------------------------------------------------------------- |
| Q1       | Technology-facing, supports the team     | Component and component integration tests; automated, in CI                      |
| Q2       | Business-facing, supports the team       | Functional tests, examples, story tests, UX prototypes, API testing, simulations |
| Q3       | Business-facing, critiques the product   | Exploratory, **usability**, user acceptance testing; often manual                |
| Q4       | Technology-facing, critiques the product | Smoke tests and non-functional tests **except usability**; often automated       |

- **Traps:**
  - Usability is non-functional but sits in **Q3**.
  - Acceptance criteria (one story) ≠ Definition of Done (team-wide finish).
  - A stable build that passed smoke tests is an entry criterion.

📖 Full lesson: [ISTQB CTFL Test Planning: Test Plans, Entry/Exit Criteria, Estimation and Prioritization](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-planning-estimation-prioritization/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 5.2 Risk Management

- **Risk management** = **risk analysis** (identification + assessment) + **risk control** (mitigation + monitoring). **Risk-based testing** selects, prioritises and manages test activities on that basis.
- A **risk** has two attributes:
  - **Likelihood**: a probability greater than 0 and less than 1. At 0 it isn't a risk; at 1 it's an issue.
  - **Impact**: the harm if it occurs.
  - Together they give the **risk level**.
- **Quantitative** risk level = likelihood × impact. Multiply; don't add. Example: L4 × I3 = 12 ranks above L2 × I5 = 10. **Qualitative** uses a risk matrix (low/medium/high). The two can be mixed.

|               | Project risk                                                 | Product risk                                                                                                                                                                            |
| ------------- | ------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Concerns      | Managing and controlling the project                         | Quality characteristics of the product                                                                                                                                                  |
| Examples      | Late deliveries, staff leaving, wrong estimates, budget cuts | Missing or wrong functions, bad calculations, runtime errors, poor architecture, slow response, poor UX, security vulnerabilities                                                       |
| If it happens | Schedule, budget or scope suffer                             | User dissatisfaction; lost revenue, trust or reputation; third-party damage; high maintenance and help-desk load; criminal penalties; in extreme cases physical damage, injury or death |
| Handled by    | Management action                                            | Testing and other quality measures                                                                                                                                                      |

- **Project risk categories:**
  - **Organisational**: delays, inaccurate estimates, cost-cutting.
  - **People**: skills, conflicts, communication, staff shortage.
  - **Technical**: **scope creep**, poor tool support.
  - **Supplier**: third-party non-delivery, bankruptcy of a supporting company.
- **Product risk analysis** aims to focus test effort so **residual** product risk is minimised. It should start **early in the SDLC**.
  - **Identification** produces the list (brainstorming, workshops, interviews, cause-effect diagrams).
  - **Assessment** categorises, rates likelihood, impact and level, prioritises, and proposes responses. Categorising helps assign similar mitigations.
- **Analysis results determine:**
  - test scope
  - test levels and proposed test types
  - techniques and coverage
  - effort estimates
  - prioritization, so critical defects are found early
  - whether non-testing activities could also reduce risk
- **Responses:**
  - **mitigation by testing**
  - **acceptance**: recorded, no further action
  - **transfer**, e.g. insurance
  - **contingency plan**
  - These can be combined.
- **Mitigation by testing:**
  - testers with the right skills
  - suitable independence
  - reviews and static analysis
  - suitable techniques and coverage
  - **test types that match the quality characteristic** (a compatibility risk needs compatibility testing)
  - dynamic and regression testing
- **Risk monitoring** checks that mitigations work, refines the assessment and catches **emerging** risks. It is not test monitoring.
- **Traps:**
  - "The CI server may be down in the last cycle" is a **project** risk.
  - "Fails on older OS versions" is a **product** (compatibility) risk.
  - Testing doesn't mitigate project risks.

📖 Full lesson: [ISTQB CTFL Risk Management: Risk Level, Project and Product Risks, Risk-based Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-risk-management-product-project-risks/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 5.3 Test Monitoring, Test Control and Test Completion

- **Monitoring** gathers information to assess progress and whether **exit criteria** are met. **Control** acts on it through **control directives**. **Completion** consolidates experience and testware at milestones.

| Control directive                           | Trigger                                   |
| ------------------------------------------- | ----------------------------------------- |
| Reprioritise tests                          | An identified risk becomes an issue       |
| Re-evaluate entry/exit criteria for an item | The test item was reworked                |
| Adjust the test schedule                    | Late test environment or other dependency |
| Add resources when and where needed         | Capacity shortfall                        |

- **Completion milestones:**
  - a test level is completed
  - an agile iteration finishes
  - a test project is completed **or cancelled**
  - a system is released
  - a maintenance release is completed
- **Metrics** show progress against schedule and budget, the current quality of the test object, and the effectiveness of testing.

| Category         | Examples                                                                                               |
| ---------------- | ------------------------------------------------------------------------------------------------------ |
| Project progress | Task completion, resource usage, **test effort**                                                       |
| Test progress    | Test case implementation, environment preparation, run/not run, passed/failed, **test execution time** |
| Product quality  | Availability, response time, **mean time to failure**                                                  |
| Defect           | Number and priority found/fixed, **defect density**, **defect detection percentage**                   |
| Risk             | Residual risk level                                                                                    |
| Coverage         | Requirements coverage, code coverage                                                                   |
| Cost             | Cost of testing, organisational cost of quality                                                        |

- Defect detection percentage = defects found by testing ÷ all defects (including those found later). Defect density = defects relative to size.

|           | Test progress report                                             | Test completion report                                                                                              |
| --------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| Purpose   | Support ongoing control                                          | Summarise a finished stage; inform later testing                                                                    |
| When      | Regularly (daily, weekly)                                        | Once, at completion                                                                                                 |
| Only here | Testing planned for the next period; new and changed risks       | Evaluation of testing and quality against the original plan; unmitigated risks and unfixed defects; lessons learned |
| Both      | Period/summary, deviations, impediments and workarounds, metrics |                                                                                                                     |

- **Audience** shapes content, formality and frequency. **ISO/IEC/IEEE 29119-3** has templates for test progress reports (which it calls **test status reports**) and test completion reports.
- **Communicating status:** verbal, dashboards (CI/CD, task boards, burn-down), email and chat, online documentation, formal reports. More formal communication suits **distributed teams**. Tailor the content to each stakeholder.
- **Traps:**
  - Noting a problem without acting on it is still monitoring.
  - Completion happens even if the exit criteria weren't met; the report says which ones.
  - Test effort is a project metric; execution time is a test progress metric.

📖 Full lesson: [ISTQB CTFL Test Monitoring, Test Control and Test Completion: Metrics, Test Reports and Status Communication](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-monitoring-control-completion-reports/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 5.4 Configuration Management

- **Configuration management (CM)** identifies, controls and tracks work products as **configuration items**. It answers: which versions of what were used, and what changed?
- **Configuration items** include **testware** (test plans, strategies, conditions, cases, scripts, results, logs, reports) **and test items**. A configuration item can be one script, a suite or a whole environment.
- For a **complex item** such as a test environment, CM records its constituent items, their **relationships** and **versions**, so the environment can be rebuilt exactly.
- **Baseline:** a configuration item approved for testing becomes a baseline. After that it changes **only through formal change control**: request, assess, approve and record **before** the change is made. Change control is not a freeze.
- CM records the changed items when a new baseline is created, so you can **revert to a previous baseline and reproduce earlier test results**. Superseded baselines are kept.
- **CM ensures:**
  1. All items, including test items, are **uniquely identified, version controlled, tracked for changes and related** to each other (for traceability).
  2. Documentation and software items are **referenced unambiguously** in testware. "The newer driver" fails this rule; an identifier plus a version passes.
- **DevOps:** automated CM is normally part of the CI/CD pipeline. Frequent builds make CM more important.
- **Traps:**
  - CM manages versions of work products, not risks, defects or progress.
  - A draft isn't a baseline until it is formally approved.
  - Documenting a change after making it is not change control.

📖 Full lesson: [ISTQB CTFL Configuration Management in Testing: Configuration Items, Baselines and Change Control](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-configuration-management-in-testing/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 5.5 Defect Management

- The objective is **K3: prepare a defect report**. At a minimum the process has a **workflow from discovery to closure** plus **classification rules**, and **all involved stakeholders** follow it.
- **Workflow:** **log** → **analyse and classify** → **decide a response** (fix, or keep as is) → **close**.
- A reported anomaly may turn out to be a **real defect**, a **false positive** (the problem is in the test, its data or the environment) or a **change request** (works as specified, but stakeholders want it changed). A false negative is a test that passes despite a defect, so it never produces a report.
- Anomalies found by **static testing**, especially static analysis, are handled in a similar way.
- **Objectives of a defect report:**
  - give enough information to **resolve** the issue
  - **track work-product quality**
  - provide ideas to **improve the development and test process**
- **Typical content (dynamic testing):**
  - unique identifier
  - title
  - date, issuing organisation, and author with role
  - **test object and environment** (version or build; OS, browser, device, configuration)
  - **context** (test case, test activity, SDLC phase, technique, checklist, test data)
  - **description of the failure** (reproduction steps, logs, dumps, screenshots, recordings)
  - **expected and actual results**
  - **severity**
  - **priority**
  - **status**
  - references (test case, requirement)
- Tools can auto-fill the ID, date, author and initial status. The tester supplies what only a witness can give.
- **ISO/IEC/IEEE 29119-3** provides defect report templates and calls them **incident reports**.
- **Severity** is the degree of impact on stakeholders or requirements. **Priority** is the urgency to fix. They vary independently: a crash in a disabled module is high severity and low priority, and a typo on a campaign landing page going live today is low severity and high priority.
- **Statuses:** open, deferred, duplicate, waiting to be fixed, awaiting confirmation testing, re-opened, closed, rejected.
  - **Duplicate** = a second report of an already-reported anomaly.
  - **Re-opened** = the original report, after its fix fails confirmation testing.
- **Traps:**
  - Debugging findings are added later by those resolving the defect; they aren't part of the initial report.
  - A report with only the actual result can't be checked; state the expected result too.
  - One report per anomaly.

📖 Full lesson: [ISTQB CTFL Defect Management: Workflow, Defect Reports, Severity and Priority](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-defect-management-defect-reports/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

[← Back to the study guide](../README.md)
