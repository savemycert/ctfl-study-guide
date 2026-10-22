# CTFL Study Guide: ISTQB Certified Tester Foundation Level (CTFL)

A free, open study guide for the **ISTQB Certified Tester Foundation Level (CTFL) (CTFL)** exam: revision notes for every domain, side-by-side comparisons of commonly confused services, a glossary, 20 worked sample questions, and the official syllabus as a checklist with a full free lesson for every topic.

Maintained by [SaveMyCert](https://www.savemycert.com/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide), where you can read every lesson free, [practice with explained questions](https://www.savemycert.com/practice/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide) and [take timed mock exams](https://www.savemycert.com/mocks/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide).

## Contents

- [Exam at a glance](#exam-at-a-glance)
- [Exam domains](#exam-domains)
- [What is in this repo](#what-is-in-this-repo)
- [Syllabus checklist](#syllabus-checklist)
  - [Domain 1: Fundamentals of Testing](#domain-1-fundamentals-of-testing)
  - [Domain 2: Testing Throughout the Software Development Lifecycle](#domain-2-testing-throughout-the-software-development-lifecycle)
  - [Domain 3: Static Testing](#domain-3-static-testing)
  - [Domain 4: Test Analysis and Design](#domain-4-test-analysis-and-design)
  - [Domain 5: Managing the Test Activities](#domain-5-managing-the-test-activities)
  - [Domain 6: Test Tools](#domain-6-test-tools)
- [How to study for CTFL](#how-to-study-for-ctfl)
- [Sample questions](sample-questions.md)
- [Free resources](#free-resources)

## Exam at a glance

| | |
|---|---|
| Exam code | CTFL |
| Level | Foundational |
| Questions | 40 |
| Time limit | 60 min |
| Passing score | 26 / 40 (65%) |
| Format | Multiple choice |
| Exam fee |  |
| Valid for | Lifetime |

Exam details change. Always confirm them in the official [ISTQB Certified Tester Foundation Level (CTFL) v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/) from ISTQB.

## Exam domains

| # | Domain | Weight | Topics |
|---|---|---|---|
| 1 | [Fundamentals of Testing](#domain-1-fundamentals-of-testing) | 20% | 5 |
| 2 | [Testing Throughout the Software Development Lifecycle](#domain-2-testing-throughout-the-software-development-lifecycle) | 15% | 3 |
| 3 | [Static Testing](#domain-3-static-testing) | 10% | 2 |
| 4 | [Test Analysis and Design](#domain-4-test-analysis-and-design) | 28% | 5 |
| 5 | [Managing the Test Activities](#domain-5-managing-the-test-activities) | 22% | 5 |
| 6 | [Test Tools](#domain-6-test-tools) | 5% | 2 |

That is 6 domains and 22 topics. Spend your time in proportion to the weights: the heaviest domain decides more of your score than the lightest.

## What is in this repo

| File | What it gives you |
|---|---|
| [Domain 1 notes](notes/domain-1-fundamentals-of-testing.md) | Fundamentals of Testing: condensed revision notes per topic |
| [Domain 2 notes](notes/domain-2-testing-throughout-the-software-development-lifecycle.md) | Testing Throughout the Software Development Lifecycle: condensed revision notes per topic |
| [Domain 3 notes](notes/domain-3-static-testing.md) | Static Testing: condensed revision notes per topic |
| [Domain 4 notes](notes/domain-4-test-analysis-and-design.md) | Test Analysis and Design: condensed revision notes per topic |
| [Domain 5 notes](notes/domain-5-managing-the-test-activities.md) | Managing the Test Activities: condensed revision notes per topic |
| [Domain 6 notes](notes/domain-6-test-tools.md) | Test Tools: condensed revision notes per topic |
| [Commonly confused services](comparisons.md) | Side-by-side tables of the services questions set against each other |
| [Glossary](glossary.md) | Every in-scope term and service in one sentence |
| [Sample questions](sample-questions.md) | 20 worked questions with answers and reasoning |
| [Exam-day guide](exam-day-guide.md) | Booking, testing options, scoring, results and retakes |

## Syllabus checklist

Tick each topic off once you can explain it without notes. The "Must know" facts are the ones questions turn on. Each lesson link goes to the complete, free lesson.

### Domain 1: Fundamentals of Testing

**Weight: 20%.** What testing is and why it matters: test objectives, testing vs debugging, errors/defects/failures, the seven principles, test activities, testware and roles, and essential tester skills. Official share: 8 of 40 exam questions.

📝 Revision notes: [Domain 1: Fundamentals of Testing](notes/domain-1-fundamentals-of-testing.md)

- [ ] **What is Testing?**
  <br>0.1 syllabus section 1.1. Learning objectives: FL-1.1.1 (K1) Identify typical test objectives; FL-1.1.2 (K2) Differentiate testing from debugging.
  - 📖 Lesson: [What Is Testing? CTFL Test Objectives and Testing vs Debugging](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-what-is-testing-objectives-vs-debugging/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Testing = activities to discover defects and evaluate the quality of work products (test objects); it is more than running tests.
  - Must know: Static testing examines work products without executing them and finds defects directly; dynamic testing executes the software and triggers failures.
- [ ] **Why is Testing Necessary?**
  <br>0.1 syllabus section 1.2. Learning objectives: FL-1.2.1 (K2) Exemplify why testing is necessary; FL-1.2.2 (K1) Recall the relation between testing and quality assurance; FL-1.2.3 (K2) Distinguish between root cause, error, defect, and failure.
  - 📖 Lesson: [CTFL Why Testing Is Necessary: QA vs QC, Errors and Failures](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/ctfl-why-is-testing-necessary/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Testing contributes in four ways: cost-effective defect detection, direct evaluation of quality for decisions, indirect representation of users, and meeting contractual, legal or regulatory requirements.
  - Must know: Testing improves quality indirectly: the gain comes when debugging removes the defects testing found.
- [ ] **Testing Principles**
  <br>0.1 syllabus section 1.3. Learning objectives: FL-1.3.1 (K2) Explain the seven testing principles.
  - 📖 Lesson: [ISTQB CTFL Seven Testing Principles Explained](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-seven-testing-principles/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Testing shows the presence of defects; passing tests lower the probability of undiscovered defects but never prove there are none, whatever the coverage.
  - Must know: Exhaustive testing is impossible except in trivial cases; focus effort with test techniques, test case prioritization and risk-based testing.
- [ ] **Test Activities, Testware and Test Roles**
  <br>0.1 syllabus section 1.4. Learning objectives: FL-1.4.1 (K2) Explain the different test activities and related tasks; FL-1.4.2 (K2) Explain the impact of context on the test process; FL-1.4.3 (K2) Differentiate the testware that supports the test activities; FL-1.4.4 (K2) Explain the value of maintaining traceability; FL-1.4.5 (K2) Compare the different roles in testing.
  - 📖 Lesson: [ISTQB CTFL Test Activities, Testware, Traceability and Test Roles](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-activities-testware-roles/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: The seven test activities are planning, monitoring and control, analysis, design, implementation, execution and completion; in practice they are iterative or parallel and tailored to the project.
  - Must know: Monitoring compares actual progress with the plan; control takes action to meet the test objectives.
- [ ] **Essential Skills and Good Practices in Testing**
  <br>0.1 syllabus section 1.5. Learning objectives: FL-1.5.1 (K2) Give examples of the generic skills required for testing; FL-1.5.2 (K1) Recall the advantages of the whole team approach; FL-1.5.3 (K2) Distinguish the benefits and drawbacks of independence of testing.
  - 📖 Lesson: [ISTQB CTFL Tester Skills, Whole Team Approach and Independence of Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-tester-skills-whole-team-independence/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Testing knowledge (e.g. test techniques) and analytical, critical and creative thinking increase effectiveness; technical knowledge (e.g. test tools) increases efficiency.
  - Must know: Thoroughness, curiosity, attention to detail and being methodical help find defects, especially hard-to-find ones; domain knowledge helps communicate with end users and business representatives.

### Domain 2: Testing Throughout the Software Development Lifecycle

**Weight: 15%.** Testing across development lifecycles: SDLC impact, test-first approaches, DevOps and shift left, retrospectives, test levels and test types, confirmation vs regression testing, and maintenance testing. Official share: 6 of 40 exam questions.

📝 Revision notes: [Domain 2: Testing Throughout the Software Development Lifecycle](notes/domain-2-testing-throughout-the-software-development-lifecycle.md)

- [ ] **Testing in the Context of a Software Development Lifecycle (SDLC)**
  <br>0.1 syllabus section 2.1. Learning objectives: FL-2.1.1 (K2) Explain the impact of the chosen software development lifecycle on testing; FL-2.1.2 (K1) Recall good testing practices that apply to all software development lifecycles; FL-2.1.3 (K1) Recall the examples of test-first approaches to development; FL-2.1.4 (K2) Summarize how DevOps might have an impact on testing; FL-2.1.5 (K2) Explain shift left; FL-2.1.6 (K2) Explain how retrospectives can be used as a mechanism for process improvement.
  - 📖 Lesson: [ISTQB CTFL Testing in the SDLC: Lifecycle Models, TDD/ATDD/BDD, DevOps, Shift Left and Retrospectives](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-testing-in-the-sdlc-devops-shift-left/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: The SDLC shapes the scope and timing of testing, documentation detail, techniques and approach, the extent of automation and the tester's role; it changes how testing is organised, not its principles.
  - Must know: Sequential models: early static testing and test design, but dynamic testing waits for code. Iterative models: static and dynamic testing at all levels in every iteration, with fast feedback and extensive regression testing.
- [ ] **Test Levels and Test Types**
  <br>0.1 syllabus section 2.2. Learning objectives: FL-2.2.1 (K2) Distinguish the different test levels; FL-2.2.2 (K2) Distinguish the different test types; FL-2.2.3 (K2) Distinguish confirmation testing from regression testing.
  - 📖 Lesson: [ISTQB CTFL Test Levels, Test Types, and Confirmation vs Regression Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-levels-and-test-types/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: There are five test levels: component, component integration, system, system integration and acceptance; each is an instance of the same test process.
  - Must know: Levels are distinguished by test object, objectives, test basis, defects and failures, and approach and responsibilities, not by quality characteristic.
- [ ] **Maintenance Testing**
  <br>0.1 syllabus section 2.3. Learning objectives: FL-2.3.1 (K2) Summarize maintenance testing and its triggers.
  - 📖 Lesson: [Maintenance Testing in CTFL: Categories, Triggers and Scope](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-maintenance-testing/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Maintenance testing tests changes to an operational system — to its code, its environment, or its retirement.
  - Must know: Maintenance categories follow the reason for the change: corrective (fix a defect), adaptive (fit a changed environment), improving performance, improving maintainability (ISO/IEC 14764).

### Domain 3: Static Testing

**Weight: 10%.** Static testing basics and its value versus dynamic testing, early stakeholder feedback, the review process, review roles, review types and success factors. Official share: 4 of 40 exam questions.

📝 Revision notes: [Domain 3: Static Testing](notes/domain-3-static-testing.md)

- [ ] **Static Testing Basics**
  <br>0.1 syllabus section 3.1. Learning objectives: FL-3.1.1 (K1) Recognize types of work products that can be examined by static testing; FL-3.1.2 (K2) Explain the value of static testing; FL-3.1.3 (K2) Compare and contrast static testing and dynamic testing.
  - 📖 Lesson: [ISTQB CTFL Static Testing Basics: Work Products, Value and Static vs Dynamic Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-static-testing-basics/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Static testing examines work products without executing the software; its two forms are manual reviews and tool-supported static analysis.
  - Must know: Its objectives are improving quality, detecting defects and assessing readability, completeness, correctness, testability and consistency; it serves both verification and validation.
- [ ] **Feedback and Review Process**
  <br>0.1 syllabus section 3.2. Learning objectives: FL-3.2.1 (K1) Identify the benefits of early and frequent stakeholder feedback; FL-3.2.2 (K2) Summarize the activities of the review process; FL-3.2.3 (K1) Recall which responsibilities are assigned to the principal roles when performing reviews; FL-3.2.4 (K2) Compare and contrast the different review types; FL-3.2.5 (K1) Recall the factors that contribute to a successful review.
  - 📖 Lesson: [ISTQB CTFL Feedback and Review Process: Activities, Roles, Review Types and Success Factors](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-review-process-types-roles/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Early and frequent stakeholder feedback surfaces quality problems early, prevents requirement misunderstandings, gets changes in sooner and keeps the team on the most valuable, risk-reducing features.
  - Must know: Too little stakeholder involvement risks a product that misses the stakeholders' original or current vision, with costly rework, missed deadlines, blame games or project failure.

### Domain 4: Test Analysis and Design

**Weight: 28%.** Test techniques: black-box (equivalence partitioning, boundary value analysis, decision tables, state transitions), white-box (statement and branch testing), experience-based techniques and collaboration-based approaches (user stories, acceptance criteria, ATDD). Official share: 11 of 40 exam questions.

📝 Revision notes: [Domain 4: Test Analysis and Design](notes/domain-4-test-analysis-and-design.md)

- [ ] **Test Techniques Overview**
  <br>0.1 syllabus section 4.1. Learning objectives: FL-4.1.1 (K2) Distinguish black- box test techniques, white-box test techniques and experience-based test techniques.
  - 📖 Lesson: [ISTQB CTFL Test Techniques Overview: Black-box vs White-box vs Experience-based](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-techniques-overview/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Test techniques support test analysis (what to test) and test design (how to test).
  - Must know: Because exhaustive testing is impossible, techniques derive a relatively small but sufficient set of test cases systematically.
- [ ] **Black-box Test Techniques**
  <br>0.1 syllabus section 4.2. Learning objectives: FL-4.2.1 (K3) Use equivalence partitioning to derive test cases; FL-4.2.2 (K3) Use boundary value analysis to derive test cases; FL-4.2.3 (K3) Use decision table testing to derive test cases; FL-4.2.4 (K3) Use state transition testing to derive test cases.
  - 📖 Lesson: [ISTQB CTFL Black-box Test Techniques: Equivalence Partitioning, Boundary Value Analysis, Decision Tables and State Transitions](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-black-box-test-techniques/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Equivalence partitions must not overlap and must be non-empty; they can be identified for any data element (inputs, outputs, configuration, internal and time-related values) and can be ordered or unordered.
  - Must know: A valid partition holds values the test object should process and an invalid partition values it should ignore or reject (definitions can vary between teams); 100% EP coverage needs every partition, valid and invalid, exercised at least once.
- [ ] **White-box Test Techniques**
  <br>0.1 syllabus section 4.3. Learning objectives: FL-4.3.1 (K2) Explain statement testing; FL-4.3.2 (K2) Explain branch testing; FL-4.3.3 (K2) Explain the value of white-box testing.
  - 📖 Lesson: [ISTQB CTFL White-box Test Techniques: Statement Coverage, Branch Coverage and the Value of White-box Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-white-box-statement-branch-coverage/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Statement coverage = executable statements exercised ÷ total executable statements; branch coverage = branches exercised ÷ total branches; both count each item once across the whole suite.
  - Must know: 100% statement coverage means every executable statement ran at least once, so a defective statement was executed and may have caused a failure — not that it did.
- [ ] **Experience-based Test Techniques**
  <br>0.1 syllabus section 4.4. Learning objectives: FL-4.4.1 (K2) Explain error guessing; FL-4.4.2 (K2) Explain exploratory testing; FL-4.4.3 (K2) Explain checklist-based testing.
  - 📖 Lesson: [ISTQB CTFL Experience-based Test Techniques: Error Guessing, Exploratory and Checklist-based Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-experience-based-test-techniques/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Error guessing anticipates errors, defects and failures from how the application worked before, the errors developers tend to make and failures in similar applications.
  - Must know: Anticipated errors fall into input, output, logic, computation, interfaces and data.
- [ ] **Collaboration-based Test Approaches**
  <br>0.1 syllabus section 4.5. Learning objectives: FL-4.5.1 (K2) Explain how to write user stories in collaboration with developers and business representatives; FL-4.5.2 (K2) Classify the different options for writing acceptance criteria; FL-4.5.3 (K3) Use acceptance test-driven development (ATDD) to derive test cases.
  - 📖 Lesson: [ISTQB CTFL Collaboration-based Test Approaches: User Stories, Acceptance Criteria and ATDD](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-user-stories-acceptance-criteria-atdd/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: A user story has 3 Cs: Card (the medium), Conversation (how the software will be used, documented or verbal) and Confirmation (the acceptance criteria).
  - Must know: Story template: As a [role], I want [goal], so that [resulting business value for the role].

### Domain 5: Managing the Test Activities

**Weight: 22%.** Managing testing: test plans, entry/exit criteria, estimation, prioritization, the test pyramid and quadrants, risk management, monitoring/control/completion and reporting, configuration management and defect reports. Official share: 9 of 40 exam questions.

📝 Revision notes: [Domain 5: Managing the Test Activities](notes/domain-5-managing-the-test-activities.md)

- [ ] **Test Planning**
  <br>0.1 syllabus section 5.1. Learning objectives: FL-5.1.1 (K2) Exemplify the purpose and content of a test plan; FL-5.1.2 (K1) Recognize how a tester adds value to iteration and release planning; FL-5.1.3 (K2) Compare and contrast entry criteria and exit criteria; FL-5.1.4 (K3) Use estimation techniques to calculate the required test effort; FL-5.1.5 (K3) Apply test case prioritization; FL-5.1.6 (K1) Recall the concepts of the test pyramid; FL-5.1.7 (K2) Summarize the testing quadrants and their relationships with test levels and test types.
  - 📖 Lesson: [ISTQB CTFL Test Planning: Test Plans, Entry/Exit Criteria, Estimation and Prioritization](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-planning-estimation-prioritization/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: A test plan documents the means and schedule for achieving the test objectives and communicates them; reports describe testing already done.
  - Must know: The test approach holds test levels and types, techniques, deliverables, entry/exit criteria, independence, metrics, test data and environment needs, and deviations from policy or strategy.
- [ ] **Risk Management**
  <br>0.1 syllabus section 5.2. Learning objectives: FL-5.2.1 (K1) Identify risk level by using risk likelihood and risk impact; FL-5.2.2 (K2) Distinguish between project risks and product risks; FL-5.2.3 (K2) Explain how product risk analysis may influence thoroughness and test scope; FL-5.2.4 (K2) Explain what measures can be taken in response to analyzed product risks.
  - 📖 Lesson: [ISTQB CTFL Risk Management: Risk Level, Project and Product Risks, Risk-based Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-risk-management-product-project-risks/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Risk management = risk analysis (identification + assessment) and risk control (mitigation + monitoring); risk-based testing selects, prioritizes and manages test activities on that basis.
  - Must know: A risk has two attributes: likelihood (probability greater than zero and less than one) and impact (the harm). Together they give the risk level.
- [ ] **Test Monitoring, Test Control and Test Completion**
  <br>0.1 syllabus section 5.3. Learning objectives: FL-5.3.1 (K1) Recall metrics used for testing; FL-5.3.2 (K2) Summarize the purposes, content, and audiences for test reports; FL-5.3.3 (K2) Exemplify how to communicate the status of testing.
  - 📖 Lesson: [ISTQB CTFL Test Monitoring, Test Control and Test Completion: Metrics, Test Reports and Status Communication](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-monitoring-control-completion-reports/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Test monitoring gathers information to assess progress and whether exit criteria are met; test control acts on it with control directives; test completion consolidates experience and testware at milestones.
  - Must know: Control directives match triggers: reprioritize tests when a risk becomes an issue, re-evaluate entry/exit criteria after rework, adjust the schedule for a late test environment, add resources where testing falls behind.
- [ ] **Configuration Management**
  <br>0.1 syllabus section 5.4. Learning objectives: FL-5.4.1 (K2) Summarize how configuration management supports testing.
  - 📖 Lesson: [ISTQB CTFL Configuration Management in Testing: Configuration Items, Baselines and Change Control](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-configuration-management-in-testing/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Configuration management identifies, controls and tracks work products as configuration items; it is about versions of work products, not risks, defects or progress.
  - Must know: Testware (test plans, test strategies, test conditions, test cases, test scripts, test results, test logs, test reports) and test items are all configuration items.
- [ ] **Defect Management**
  <br>0.1 syllabus section 5.5. Learning objectives: FL-5.5.1 (K3) Prepare a defect report.
  - 📖 Lesson: [ISTQB CTFL Defect Management: Workflow, Defect Reports, Severity and Priority](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-defect-management-defect-reports/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: The defect management workflow is: log the anomaly, analyze and classify it, decide on a response (fix or keep as it is), then close the report.
  - Must know: At a minimum, the process includes a workflow from discovery to closure and rules for classification, and all involved stakeholders follow it.

### Domain 6: Test Tools

**Weight: 5%.** Tool support for testing and the benefits and risks of test automation. Official share: 2 of 40 exam questions.

📝 Revision notes: [Domain 6: Test Tools](notes/domain-6-test-tools.md)

- [ ] **Tool Support for Testing**
  <br>0.1 syllabus section 6.1. Learning objectives: FL-6.1.1 (K2) Explain how different types of test tools support testing.
  - 📖 Lesson: [ISTQB CTFL Tool Support for Testing: Test Tool Categories Explained](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-tools-tool-support-for-testing/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Test tools support and facilitate test activities; the syllabus categories are examples, not a closed list.
  - Must know: Management tools increase test process efficiency by managing the SDLC, requirements, tests, defects and configuration, including traceability and version control of testware.
- [ ] **Benefits and Risks of Test Automation**
  <br>0.1 syllabus section 6.2. Learning objectives: FL-6.2.1 (K1) Recall the benefits and risks of test automation.
  - 📖 Lesson: [ISTQB CTFL Benefits and Risks of Test Automation](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-automation-benefits-risks/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
  - Must know: Simply acquiring a tool does not guarantee success; lasting benefits need effort for introduction, maintenance and training, and risks need analysis and mitigation.
  - Must know: Time saved: less repetitive manual work — running regression tests, re-entering test data, comparing expected and actual results, checking coding standards.

## How to study for CTFL

1. **Read the lesson for each topic** in the checklist above, starting with the heaviest domain. Every lesson is free on the [CTFL revision notes](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide).
2. **Practice straight after reading.** Answer [CTFL practice questions](https://www.savemycert.com/practice/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide) on the topic you just read. Each option comes with an explanation of why it is right or wrong.
3. **Review what you got wrong**, re-read that lesson section, and tick the topic off only when you get its questions right.
4. **Take a full-length [CTFL mock exam](https://www.savemycert.com/mocks/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)** under the real time limit. Aim to pass mocks comfortably before you book.
5. **On the last day**, skim the [CTFL cheat sheet](https://www.savemycert.com/cheat-sheet/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide) instead of starting anything new.

## Sample questions

[sample-questions.md](sample-questions.md) has 20 worked CTFL questions with the answer, why each option is right or wrong, and the reasoning steps.

## Free resources

- [ISTQB Certified Tester Foundation Level (CTFL) v4.0](https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/): the official source (ISTQB)
- [CTFL certification overview](https://www.savemycert.com/certifications/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)
- [CTFL revision notes](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide): every lesson, free to read
- [CTFL practice questions](https://www.savemycert.com/practice/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide): with an explanation on every option
- [CTFL mock exams](https://www.savemycert.com/mocks/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide): full-length and timed
- [CTFL cheat sheet](https://www.savemycert.com/cheat-sheet/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide): the key facts on one page
- [All certification study guides](https://github.com/savemycert/certification-study-guides)

## Contributing

Spotted an error or an out-of-date fact? [Open an issue](../../issues) with the topic and a link to the official source. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License and disclaimer

This guide is licensed under [CC BY 4.0](LICENSE). You can reuse and adapt it, including commercially, as long as you credit **SaveMyCert** with a link to https://www.savemycert.com/.

This is an independent study resource. It is not affiliated with or endorsed by ISTQB. ISTQB Certified Tester Foundation Level (CTFL) and CTFL are trademarks of their respective owner. Exam domains and weights are taken from the official exam guide linked above.
