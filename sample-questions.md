# CTFL Sample Questions with Answers

20 worked practice questions for the **ISTQB Certified Tester Foundation Level (CTFL)** exam. Try each one before you open the answer.

For many more, with the same explanation on every option, use the [CTFL practice questions](https://www.savemycert.com/practice/istqb-certified-tester-foundation-level/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide) on SaveMyCert.

## Question 1

*Fundamentals of Testing*

**Which of the following BEST describes software testing?** Choose one.

- **a.** A set of activities that improve the development process to reduce the defects introduced
- **b.** A set of activities that execute the software to demonstrate that it works as specified
- **c.** A set of activities to discover defects and evaluate the quality of software work products
- **d.** A set of activities to find, analyze and remove the causes of failures in the software code

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Improving the process to prevent defects describes quality assurance, which is process-oriented. Testing evaluates the product.
- **b** ❌ This is a common misconception. Testing also covers static testing without execution, and it aims to find defects, not merely to show the software works.
- **c** ✅ This is the definition of testing: it finds defects and evaluates the quality of the test object, which can be any software work product.
- **d** ❌ Finding, analyzing and removing the causes of failures is debugging, a development activity that follows testing.

**The concept.** Software testing is a set of activities to discover defects and evaluate the quality of software artifacts.

**Why this is correct.** Testing has two purposes in its definition: discovering defects and evaluating quality. Its test objects are software work products in general, not only running code. Removing the causes of failures is debugging, and improving the process is quality assurance. Executing software to show that it works is the misconception that testing is just running tests.

**How to reason it out**

1. Recall the two parts of the definition: discover defects, evaluate quality.
2. Remove the option that describes debugging (finding and removing causes).
3. Remove the option that describes process improvement (quality assurance).
4. Reject the narrow view that testing only executes software to show it works.

> **Exam tip:** Testing = discover defects + evaluate quality of any software work product.

</details>

📖 Learn this topic: [What Is Testing? CTFL Test Objectives and Testing vs Debugging](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-what-is-testing-objectives-vs-debugging/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 2

*Fundamentals of Testing*

**A project manager says: "Testing starts when the first build is installed and the first test case is executed." Which statement CORRECTLY assesses this view?** Choose one.

- **a.** It is correct, as a defect in a work product can be found by a test once the software fails in execution
- **b.** It is a misconception, as testing starts when developers begin debugging the first units of the code
- **c.** It is correct for testing, as examining requirements without execution is a quality assurance activity instead
- **d.** It is a misconception, as testing also covers examining work products such as requirements without execution

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Static testing finds defects directly in work products without any failure. Waiting for execution is not the only way to find defects.
- **b** ❌ Debugging is not testing. It is the activity of finding and removing the causes of failures after testing has revealed them.
- **c** ❌ Reviews and static analysis are static testing, which is part of testing. Quality assurance concerns the process, not examining work products.
- **d** ✅ Static testing, such as reviewing requirements or user stories, is testing even though nothing is executed, and it can start long before a build exists.

**The concept.** Testing includes both dynamic testing (with execution) and static testing (without execution).

**Why this is correct.** The manager equates testing with executing test cases. The syllabus calls this a common misconception: testing also includes static testing, such as reviews of requirements, user stories and code, which needs no execution. The tempting distractor reclassifies reviews as quality assurance, but quality assurance is about the process, while reviewing a work product is testing.

**How to reason it out**

1. Identify the claim: testing equals running test cases on a build.
2. Recall that static testing is part of testing and needs no execution.
3. Check whether reviews of work products are testing or quality assurance: they are static testing.
4. Reject the option that confuses debugging with testing.

> **Exam tip:** Reviewing a requirement is testing too: static testing needs no execution.

</details>

📖 Learn this topic: [What Is Testing? CTFL Test Objectives and Testing vs Debugging](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-what-is-testing-objectives-vs-debugging/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 3

*Fundamentals of Testing*

**Which statement BEST describes how testing contributes to higher quality test objects?** Choose one.

- **a.** Testing demonstrates that no defects remain in the test object before it is released
- **b.** Defects are removed from the test object by the testers while test execution is running
- **c.** Detected defects are removed through debugging, which raises the quality of the test object
- **d.** Quality is built into the test object by defining and enforcing the processes the team follows

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Testing can show that defects are present but cannot prove there are none, so this is not how testing raises quality.
- **b** ❌ Removing defects is debugging, a development activity separate from testing. Test execution finds failures; it does not correct the code.
- **c** ✅ Testing is a cost-effective way to detect defects. Removing them (debugging) improves the test object, so testing contributes to quality indirectly.
- **d** ❌ Defining and improving processes is quality assurance, which is process-oriented and preventive. Testing works on the product, not the process.

**The concept.** Testing contributes to quality indirectly: it detects defects cost-effectively, and their later removal improves the test object.

**Why this is correct.** Testing finds defects, and the improvement comes when those defects are removed, which is debugging. That is why the contribution is indirect. Saying testers remove defects during execution mixes up testing and debugging, and enforcing processes describes quality assurance.

**How to reason it out**

1. Ask what testing itself does to the test object: it detects defects.
2. Ask what actually changes the test object: removing the defects, which is debugging.
3. Reject options that give testing the debugging or process role, or claim it proves there are no defects.

> **Exam tip:** Testing finds defects; fixing them raises quality, so testing's contribution is indirect.

</details>

📖 Learn this topic: [CTFL Why Testing Is Necessary: QA vs QC, Errors and Failures](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/ctfl-why-is-testing-necessary/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 4

*Fundamentals of Testing*

**A release passed all 1,200 regression tests with no failures. Which conclusion is CORRECT according to the testing principles?** Choose one.

- **a.** The tests showed that the parts of the release the suite exercised are free of defects
- **b.** The tests showed a lower chance of undetected defects, but not that none remain
- **c.** The tests showed that further testing of this release would no longer add any value
- **d.** The tests showed that the release meets its users' needs as well as its specification

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Even in the exercised areas, tests check only the inputs and conditions they contain; passing them cannot prove that no defects exist there.
- **b** ✅ Testing shows the presence, not the absence, of defects: a clean run reduces the probability that defects remain undiscovered, but it is not a proof of correctness.
- **c** ❌ Because defects can remain undiscovered, new or different tests can still find them; a clean run does not make further testing worthless.
- **d** ❌ Passing tests says nothing about whether the system is what users need; assuming it does is the absence-of-defects fallacy.

**The concept.** Testing shows the presence, not the absence, of defects.

**Why this is correct.** A test that fails demonstrates that a defect exists; a test that passes only shows that this particular check found nothing. However many tests pass, testing cannot prove that a test object is correct — it only reduces the probability that defects remain undiscovered. The distractors all turn a clean run into a stronger conclusion: defect-free exercised areas, fitness for users, or no value in further testing.

**How to reason it out**

1. Identify what the evidence is: a set of passing tests.
2. Recall that tests can demonstrate defects but cannot prove their absence.
3. Reject every option that turns a passing run into a guarantee.
4. Choose the option that describes reduced risk rather than proof.

> **Exam tip:** Passing tests reduce risk; they never prove there are no defects.

</details>

📖 Learn this topic: [ISTQB CTFL Seven Testing Principles Explained](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-seven-testing-principles/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 5

*Testing Throughout the Software Development Lifecycle*

**Which of the following aspects of testing is directly influenced by the choice of software development lifecycle?** Choose one.

- **a.** The level of detail of the test documentation
- **b.** The distinction between an error and a defect
- **c.** The difference between verification and validation
- **d.** The principle that exhaustive testing is impossible

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ The SDLC shapes how much documentation is produced; Agile, for example, favours lightweight work products.
- **b** ❌ Error, defect and failure are defined the same way whatever lifecycle the team follows.
- **c** ❌ Verification and validation keep their meaning in every lifecycle model.
- **d** ❌ The testing principles hold in every lifecycle; the SDLC does not change them.

**The concept.** The chosen SDLC influences the scope and timing of test activities, the detail of test documentation, test techniques and approach, the extent of test automation, and the tester's role.

**Why this is correct.** How much a team documents its testing depends on the lifecycle: sequential models tend to produce detailed documents up front, while Agile prefers lightweight work products. The other options are fundamental definitions and principles of testing. They are tempting because they are true statements, but they hold in every lifecycle and so are not influenced by it.

**How to reason it out**

1. Recall the list of things the SDLC affects: scope and timing, documentation detail, techniques, automation, tester role.
2. Check each option against that list.
3. Recognise that terminology and principles are lifecycle-independent.
4. Choose the level of detail of the test documentation.

> **Exam tip:** The SDLC changes how testing is done, not what testing terms and principles mean.

</details>

📖 Learn this topic: [ISTQB CTFL Testing in the SDLC: Lifecycle Models, TDD/ATDD/BDD, DevOps, Shift Left and Retrospectives](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-testing-in-the-sdlc-devops-shift-left/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 6

*Testing Throughout the Software Development Lifecycle*

**A product team moves from the V-model to Scrum. Which TWO testing aspects would be expected to change as a direct result? (Select TWO.)** Choose 2.

- **a.** The fact that testing shows the presence of defects
- **b.** The meaning of a test case as defined in the glossary
- **c.** The need to compare actual and expected results
- **d.** The extent of test automation used for regression
- **e.** The role and responsibilities of the testers

<details>
<summary>Show answer and explanation</summary>

**Answer: d, e**

- **a** ❌ This is a testing principle; it holds in every lifecycle.
- **b** ❌ Glossary definitions do not depend on the lifecycle the team uses.
- **c** ❌ Comparing actual with expected results is part of test execution in every lifecycle.
- **d** ✅ Short iterations need fast, repeatable regression testing, so the extent of automation changes.
- **e** ✅ The tester's role is shaped by the SDLC; in Scrum testers work inside the cross-functional team.

**The concept.** The SDLC affects the scope and timing of test activities, documentation detail, techniques and approach, the extent of test automation, and the role and responsibilities of testers.

**Why this is correct.** Moving to Scrum shortens the delivery cycle, so regression testing must be fast and is largely automated, and testers become members of a cross-functional team with different responsibilities. The remaining options describe a testing principle, a core execution task and a glossary definition. They are true in both models, so the change of lifecycle does not alter them.

**How to reason it out**

1. List what the SDLC influences.
2. Match automation extent and tester role to that list.
3. Eliminate principles, core tasks and definitions that apply in every model.
4. Choose automation extent and tester role.

> **Exam tip:** Lifecycle change moves automation, documentation, techniques, timing and roles — not fundamentals.

</details>

📖 Learn this topic: [ISTQB CTFL Testing in the SDLC: Lifecycle Models, TDD/ATDD/BDD, DevOps, Shift Left and Retrospectives](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-testing-in-the-sdlc-devops-shift-left/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 7

*Testing Throughout the Software Development Lifecycle*

**A developer writes automated tests that call one pricing class directly, with its database dependency replaced by a stub, and runs them in her IDE. Which test level is this?** Choose one.

- **a.** Component integration testing
- **b.** System integration testing
- **c.** Component testing
- **d.** System testing

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Component integration testing targets the interfaces between components; here the only other component is replaced by a stub.
- **b** ❌ System integration testing checks interfaces with other systems and external services, not one class.
- **c** ✅ Testing a single component in isolation, by the developer in the development environment with stubs or a unit test framework, is component testing.
- **d** ❌ System testing exercises the whole integrated system, not one class with its dependencies stubbed.

**The concept.** Component testing (unit testing) focuses on components in isolation. It often needs support such as test harnesses or unit test frameworks and is normally performed by developers in their development environments.

**Why this is correct.** The test object is one class, its dependency is replaced by a stub so the class is isolated, and the developer runs the tests in her own environment. Those are the defining traits of component testing. Component integration testing is tempting because a database dependency is mentioned, but stubbing it out removes the interaction that integration testing would examine.

**How to reason it out**

1. Identify the test object: a single class.
2. Notice the dependency is stubbed, so the class is tested in isolation.
3. Note who runs it and where: a developer in her development environment.
4. Choose component testing.

> **Exam tip:** One component, isolated with stubs or a harness, run by its developer: component testing.

</details>

📖 Learn this topic: [ISTQB CTFL Test Levels, Test Types, and Confirmation vs Regression Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-levels-and-test-types/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 8

*Static Testing*

**Which work product is LEAST appropriate to examine with static testing?** Choose one.

- **a.** A third-party executable delivered without any of its source code
- **b.** A test charter prepared for a time-boxed exploratory testing session
- **c.** A contract agreed with an outsourced supplier of testing services
- **d.** A product backlog item together with its written acceptance criteria

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Third-party executable code is hard for people to interpret and, for legal reasons, should not be analysed by tools, so it is not an appropriate static testing target.
- **b** ❌ Test charters are testware that can be read and understood, so they can be reviewed like any other work product.
- **c** ❌ Contracts are listed among the work products that can be reviewed: anything people can read and understand can be reviewed.
- **d** ❌ Backlog items and their acceptance criteria are typical review targets, checked for completeness and testability.

**The concept.** Almost any work product can be examined by static testing, as long as people can read and understand it (for reviews) or it has a structure a tool can check (for static analysis).

**Why this is correct.** Requirements, code, test plans, test cases, backlog items, test charters, project documentation, contracts and models can all be examined statically. The exception is a work product that is difficult for humans to interpret and should not be analysed by tools, such as third-party executable code, where legal restrictions apply. The contract and the test charter are tempting because they are not technical artefacts, but being readable is what qualifies a work product for a review.

**How to reason it out**

1. Ask whether people can read and understand each work product.
2. Ask whether a tool may legally and practically analyse it.
3. Notice that the executable is unreadable to people and off-limits to tools.
4. Choose the third-party executable.

> **Exam tip:** If people can read it, it can be reviewed; third-party executables are the classic exception.

</details>

📖 Learn this topic: [ISTQB CTFL Static Testing Basics: Work Products, Value and Static vs Dynamic Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-static-testing-basics/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 9

*Static Testing*

**A team wants a tool to check work products for defects automatically. Which work product is BEST suited to this static analysis?** Choose one.

- **a.** A narrative test charter listing the goals of an exploratory session
- **b.** A design model written in a notation that has a formal syntax
- **c.** A set of whiteboard sketches photographed after a design meeting
- **d.** A free-text summary of the interviews held with stakeholders

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ A narrative charter is readable and reviewable, but its loose prose gives a tool no formal syntax to check.
- **b** ✅ Static analysis needs a structure to check against, such as a model, code or text with a formal syntax.
- **c** ❌ Hand-drawn sketches can be discussed in a review, but they have no formal structure for a tool to analyse.
- **d** ❌ Free text with no formal syntax can be reviewed by people, but a tool has little structure to check it against.

**The concept.** Any readable work product can be reviewed, but static analysis also needs a structure against which the work product can be checked.

**Why this is correct.** Static analysis is tool-supported, so the tool needs rules to apply. Models, code and text with a formal syntax provide that structure. The interview summary, the sketches and the narrative charter are all valid review targets, which is what makes them tempting, but they lack the formal structure a tool would need.

**How to reason it out**

1. Notice that the stem asks for automatic, tool-based checking.
2. Recall that static analysis needs a formal structure to check against.
3. Find the only work product with a formal syntax.
4. Choose the design model.

> **Exam tip:** Reviews need readability; static analysis needs structure.

</details>

📖 Learn this topic: [ISTQB CTFL Static Testing Basics: Work Products, Value and Static vs Dynamic Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-static-testing-basics/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 10

*Static Testing*

**Which of the following is a benefit of early and frequent stakeholder feedback?** Choose one.

- **a.** Stakeholder demonstrations at the end replace reviews of the requirements
- **b.** Requirement changes are deferred to a later release so that scope stays stable
- **c.** Potential quality problems are communicated before they become costly to fix
- **d.** Dynamic testing of the finished system can be reduced to a final smoke test

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ End-of-project demonstrations are late feedback; the benefit comes from feedback that is early and frequent.
- **b** ❌ The benefit is the opposite: changes to requirements are understood and implemented earlier, not deferred.
- **c** ✅ Early and frequent feedback lets potential quality problems surface and be communicated early, while they are still cheap to address.
- **d** ❌ Feedback reduces misunderstandings, but it does not replace dynamic testing of the system.

**The concept.** Early and frequent stakeholder feedback allows early communication of potential quality problems and helps prevent misunderstandings about requirements.

**Why this is correct.** Feedback gathered early and often shows the team, while it is still cheap to react, where the product is drifting from what stakeholders need. It does not remove the need for dynamic testing, and it does not freeze scope; it actually helps requirement changes be understood and implemented sooner. Demonstrations held only at the end are late feedback and miss the point of 'early and frequent'.

**How to reason it out**

1. Focus on the words 'early and frequent'.
2. Ask which option is about learning of problems sooner.
3. Reject options that freeze scope, replace testing or push feedback to the end.

> **Exam tip:** Early, frequent feedback surfaces quality problems while they are still cheap.

</details>

📖 Learn this topic: [ISTQB CTFL Feedback and Review Process: Activities, Roles, Review Types and Success Factors](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-review-process-types-roles/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 11

*Test Analysis and Design*

**Into which three categories does the CTFL syllabus classify test techniques?** Choose one.

- **a.** Black-box, white-box and collaboration-based
- **b.** Black-box, white-box and experience-based
- **c.** Static, dynamic and review-based techniques
- **d.** Specification-based, risk-based and exploratory

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Collaboration-based items such as ATDD are described as test approaches, not as a category of test technique.
- **b** ✅ These are exactly the three categories the syllabus uses to classify test techniques.
- **c** ❌ Static and dynamic describe kinds of testing, and reviews are a static testing activity; none of them is a category of test technique.
- **d** ❌ Specification-based is an alias of black-box, risk-based describes a test strategy, and exploratory testing is one experience-based technique; this is not the syllabus classification.

**The concept.** The syllabus classifies test techniques into three categories according to what the test cases are derived from.

**Why this is correct.** Black-box techniques use the specified behavior, white-box techniques use the internal structure, and experience-based techniques use the testers' knowledge and experience. Collaboration-based work is covered separately as an approach; static/dynamic and reviews describe kinds of testing; and a list mixing an alias, a strategy and one individual technique is not the classification.

**How to reason it out**

1. Recall what each technique category is derived from.
2. Separate technique categories from kinds of testing, strategies and individual techniques.
3. Note that collaboration-based items are called approaches, not techniques.
4. Choose black-box, white-box and experience-based.

> **Exam tip:** Three technique categories: black-box, white-box, experience-based.

</details>

📖 Learn this topic: [ISTQB CTFL Test Techniques Overview: Black-box vs White-box vs Experience-based](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-techniques-overview/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 12

*Test Analysis and Design*

**A tester designs test cases from a requirements specification without looking at the source code. Which category of test technique is this?** Choose one.

- **a.** Black-box test technique
- **b.** Collaboration-based test approach
- **c.** White-box test technique
- **d.** Experience-based test technique

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Deriving tests from the specified behavior, without reference to the internal structure, is the definition of a black-box technique.
- **b** ❌ Collaboration-based approaches focus on writing user stories and acceptance criteria together, not on deriving tests from a specification alone.
- **c** ❌ White-box techniques are based on the internal structure and processing, which the tester did not look at.
- **d** ❌ Experience-based techniques draw on the tester's knowledge and experience, not on a written specification.

**The concept.** Black-box test techniques are based on an analysis of the specified behavior of the test object, without reference to its internal structure.

**Why this is correct.** The tester's input is the requirements specification, which describes required behavior, and the code is deliberately not consulted. That is a black-box (specification-based) technique. White-box would need the code or design; experience-based would rely on the tester's own knowledge rather than a specification.

**How to reason it out**

1. Identify what the tests are derived from: a requirements specification.
2. Note that the internal structure is not used.
3. Match specified behavior without internal structure to black-box.

> **Exam tip:** Tests from the specification, not the code: black-box.

</details>

📖 Learn this topic: [ISTQB CTFL Test Techniques Overview: Black-box vs White-box vs Experience-based](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-techniques-overview/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 13

*Test Analysis and Design*

**Which statement about the partitions identified with equivalence partitioning is CORRECT?** Choose one.

- **a.** The valid partitions alone need a test value to reach full partition coverage
- **b.** A value on a shared edge belongs to both of the partitions next to it
- **c.** Each partition holds two or more values, so one value forms no partition
- **d.** Each value belongs to exactly one partition, and no partition is empty

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Full equivalence partitioning coverage counts every identified partition, the invalid ones included.
- **b** ❌ Partitions must not overlap; a value at an edge belongs to one partition only, which is what makes boundaries testable.
- **c** ❌ A partition only has to be non-empty; a partition containing a single value is perfectly valid.
- **d** ✅ Partitions must not overlap and must be non-empty sets, so every value falls into exactly one partition.

**The concept.** Equivalence partitioning divides data into partitions whose members the test object is expected to process the same way. Partitions must not overlap and must be non-empty.

**Why this is correct.** Because all values in a partition are expected to be processed the same way, one value represents the whole partition. That only works if each value sits in exactly one partition (no overlap) and every partition has at least one member (non-empty). Overlapping partitions would make the expected behaviour of the shared values ambiguous, a one-value partition is still a partition, and coverage counts invalid partitions as well as valid ones.

**How to reason it out**

1. Recall the two structural rules for partitions: no overlap, no empty partition.
2. Check each option against those rules.
3. Remember that coverage includes invalid partitions, so a 'valid only' statement is wrong.

> **Exam tip:** Partitions never overlap and are never empty: every value sits in exactly one.

</details>

📖 Learn this topic: [ISTQB CTFL Black-box Test Techniques: Equivalence Partitioning, Boundary Value Analysis, Decision Tables and State Transitions](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-black-box-test-techniques/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 14

*Test Analysis and Design*

**How is statement coverage measured?** Choose one.

- **a.** Executable statements exercised divided by all lines of source code, including comments
- **b.** Executable statements exercised by the tests divided by all executable statements
- **c.** Executable statements exercised divided by the number of test cases that were run
- **d.** Executable statements that produced a failure divided by all executable statements

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Comments and blank lines are not executable; only executable statements belong in the denominator.
- **b** ✅ This is the definition: the share of executable statements that the tests have exercised, expressed as a percentage.
- **c** ❌ Dividing by the number of test cases mixes two kinds of item; the denominator must be all executable statements.
- **d** ❌ Coverage counts statements exercised, whether or not they failed; failures are test results, not coverage.

**The concept.** Statement coverage = executable statements exercised ÷ total executable statements, as a percentage.

**Why this is correct.** Statement testing targets the executable statements in the code. Its coverage is the number of executable statements the tests exercised divided by the total number of executable statements in the test object, expressed as a percentage. Dividing by test cases or by all source lines uses the wrong denominator, and counting only statements that failed confuses coverage with test results.

**How to reason it out**

1. Identify the coverage item for statement testing: an executable statement.
2. Coverage is items exercised divided by total items of the same kind.
3. Reject denominators that are not executable statements and numerators based on results.

> **Exam tip:** Statement coverage counts executable statements exercised, as a share of all executable statements.

</details>

📖 Learn this topic: [ISTQB CTFL White-box Test Techniques: Statement Coverage, Branch Coverage and the Value of White-box Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-white-box-statement-branch-coverage/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 15

*Test Analysis and Design*

**Which of the following describes error guessing?** Choose one.

- **a.** Deliberately inserting errors into the code to evaluate the tests
- **b.** Designing, executing and evaluating tests at once while learning the object
- **c.** Deriving test cases from partitions and boundaries in the specification
- **d.** Anticipating errors, defects and failures from the tester's own knowledge

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Inserting defects on purpose to judge how good a test suite is is fault seeding (mutation), not error guessing; error guessing predicts mistakes that may already be there.
- **b** ❌ Simultaneous design, execution and evaluation while learning describes exploratory testing.
- **c** ❌ Deriving tests from partitions and boundaries is black-box testing based on the specification, not on the tester's anticipation of mistakes.
- **d** ✅ Error guessing anticipates the occurrence of errors, defects and failures based on what the tester knows.

**The concept.** Error guessing is a technique used to anticipate the occurrence of errors, defects and failures, based on the tester's knowledge.

**Why this is correct.** Error guessing starts from the tester's knowledge: how the application behaved in the past, the kinds of errors developers tend to make and the failures seen in similar applications. From that knowledge the tester predicts where things will go wrong and tests there. Partitions and boundaries come from the specification, control flow from the code, and deliberately planting errors is a way to assess the tests, not to find the mistakes developers actually made.

**How to reason it out**

1. Ask what basis each option uses to derive tests.
2. Recall that error guessing is based on the tester's knowledge of likely mistakes.
3. Reject options based on the specification, the code or planted defects.

> **Exam tip:** Error guessing: predict the mistakes, then test for them.

</details>

📖 Learn this topic: [ISTQB CTFL Experience-based Test Techniques: Error Guessing, Exploratory and Checklist-based Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-experience-based-test-techniques/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 16

*Managing the Test Activities*

**Which of the following BEST describes the purpose of a test plan?** Choose one.

- **a.** It reports the progress of the ongoing testing against the agreed schedule
- **b.** It documents the means and schedule for achieving the test objectives
- **c.** It records the detailed steps and expected results for each test case
- **d.** It summarizes the testing performed and the residual risks after a release

<details>
<summary>Show answer and explanation</summary>

**Answer: b**

- **a** ❌ Progress against the plan is reported in test progress reports during test monitoring and control, not in the plan itself.
- **b** ✅ A test plan describes the objectives, resources and processes for a test project, including how and when the objectives will be achieved.
- **c** ❌ Step-by-step instructions and expected results belong in test cases and test procedures, which are produced during test design and implementation.
- **d** ❌ A summary of completed testing and residual risk is the test completion report, produced during test completion.

**The concept.** A test plan describes the objectives, resources and processes for a test project.

**Why this is correct.** The test plan documents the means and schedule for achieving the test objectives, helps ensure the test activities meet the established criteria, and serves as a means of communication with the team and other stakeholders. Test cases and procedures hold execution detail, while progress and completion reports describe testing that has already happened.

**How to reason it out**

1. Ask whether the document looks forward (planning) or backward (reporting).
2. Separate planning documents from test design and execution work products.
3. Pick the option about how and when the objectives will be achieved.

> **Exam tip:** Test plan = how and when the test objectives will be met; reports describe what already happened.

</details>

📖 Learn this topic: [ISTQB CTFL Test Planning: Test Plans, Entry/Exit Criteria, Estimation and Prioritization](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-planning-estimation-prioritization/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 17

*Managing the Test Activities*

**Apart from producing the test plan document, which is a benefit of the test planning activity itself?** Choose one.

- **a.** Planning makes testers confront future challenges in risks, schedules, people, tools and costs
- **b.** Planning sets the exit criteria that make sure the critical defects are found before the release
- **c.** Planning produces the test cases and test data early, so that test execution can start sooner
- **d.** Planning replaces the organization's test strategy with a strategy written for this one project

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Test planning guides the testers' thinking and forces them to face future challenges related to risks, schedules, people, tools, costs and effort.
- **b** ❌ Exit criteria define when an activity can be declared complete; they cannot ensure that defects are found, because testing shows the presence of defects, not their absence.
- **c** ❌ Test cases and test data are created during test design and implementation, not as an output of test planning.
- **d** ❌ A test plan shows how testing adheres to the existing test policy and strategy, or explains why it deviates; it does not replace them.

**The concept.** Test planning guides the testers' thinking and makes them confront future challenges.

**Why this is correct.** Besides producing a document, the planning activity forces testers to think about the risks, schedules, people, tools, costs and effort the project will face. Exit criteria cannot ensure that defects are found, test cases come later in design and implementation, and the plan works within the organization's test strategy rather than replacing it.

**How to reason it out**

1. Focus on what the activity of planning gives, not the document.
2. Reject options that describe later test activities such as design or implementation.
3. Reject options that promise outcomes testing cannot ensure or that override the test strategy.

> **Exam tip:** Planning is thinking ahead: it surfaces risks, schedule, people, tool, cost and effort challenges early.

</details>

📖 Learn this topic: [ISTQB CTFL Test Planning: Test Plans, Entry/Exit Criteria, Estimation and Prioritization](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-planning-estimation-prioritization/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 18

*Managing the Test Activities*

**According to the CTFL syllabus, which pair of attributes characterizes a risk?** Choose one.

- **a.** Risk exposure and risk category
- **b.** Risk impact and risk category
- **c.** Risk likelihood and risk exposure
- **d.** Risk likelihood and risk impact

<details>
<summary>Show answer and explanation</summary>

**Answer: d**

- **a** ❌ Neither exposure nor category is one of the two attributes that characterize a risk; categories are assigned later, during risk assessment.
- **b** ❌ Impact is one attribute, but categories are assigned during risk assessment to group risks; they do not characterize an individual risk.
- **c** ❌ Likelihood is one attribute, but the syllabus pairs it with impact; exposure is not one of the two characterizing attributes.
- **d** ✅ A risk is characterized by the probability that it occurs (likelihood) and the harm it causes if it does (impact).

**The concept.** A risk is a potential event, hazard, threat or situation whose occurrence causes an adverse effect. It is characterized by two factors: risk likelihood and risk impact.

**Why this is correct.** The syllabus characterizes every risk by its likelihood (the probability of occurrence) and its impact (the consequences or harm if it occurs). Together these two determine the risk level. Exposure and category are related terms, but neither is one of the two defining attributes, so any pair containing them is wrong.

**How to reason it out**

1. Recall how the syllabus defines a risk.
2. Identify the two factors used to describe a risk: probability and harm.
3. Map them to the syllabus terms likelihood and impact.
4. Reject pairs that replace either factor with a different attribute.

> **Exam tip:** Risk = likelihood (will it happen?) + impact (how bad if it does?).

</details>

📖 Learn this topic: [ISTQB CTFL Risk Management: Risk Level, Project and Product Risks, Risk-based Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-risk-management-product-project-risks/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 19

*Managing the Test Activities*

**During system testing, a test manager compares the number of passed tests and the requirements covered so far with the exit criteria in the test plan. Which activity is this?** Choose one.

- **a.** Test control
- **b.** Test implementation
- **c.** Test monitoring
- **d.** Test completion

<details>
<summary>Show answer and explanation</summary>

**Answer: c**

- **a** ❌ Test control acts on this information by issuing directives such as reprioritizing tests; the manager here is only measuring.
- **b** ❌ Test implementation prepares testware and the test environment for execution; it does not measure results against the exit criteria.
- **c** ✅ Gathering information about testing and checking it against the exit criteria is exactly what test monitoring does.
- **d** ❌ Test completion consolidates testware and experience at a milestone; system testing is still under way.

**The concept.** Test monitoring gathers information about testing to assess progress and to measure whether the exit criteria are satisfied.

**Why this is correct.** The manager is collecting data (passed tests, requirements covered) and comparing it with the exit criteria, which is the definition of test monitoring. Test control would be the next step if the comparison showed a deviation: issuing a control directive such as reprioritizing or adding resources. Test implementation only prepares testware and the environment before execution, and test completion happens only at a milestone such as the end of the test level.

**How to reason it out**

1. Note what the manager does: collects and compares, but changes nothing.
2. Recall that monitoring measures progress against the exit criteria.
3. Recall that control would issue a corrective action based on that measurement.
4. Choose test monitoring.

> **Exam tip:** Monitoring measures; control acts on the measurement.

</details>

📖 Learn this topic: [ISTQB CTFL Test Monitoring, Test Control and Test Completion: Metrics, Test Reports and Status Communication](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-monitoring-control-completion-reports/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

## Question 20

*Test Tools*

**A test team needs one tool to keep requirements, test cases and defects linked so it can trace each requirement to its test results. Which category of test tool BEST fits?** Choose one.

- **a.** Test management tools
- **b.** DevOps tools
- **c.** Test design and implementation tools
- **d.** Collaboration tools

<details>
<summary>Show answer and explanation</summary>

**Answer: a**

- **a** ✅ Test management tools increase test process efficiency by facilitating management of the SDLC, requirements, tests, defects and configuration, which includes traceability between them.
- **b** ❌ DevOps tools support the delivery pipeline, workflow tracking, automated builds and CI/CD, not the management of requirements, tests and defects.
- **c** ❌ These tools generate test cases, test data and test procedures; keeping requirements, tests and defects linked is a management function.
- **d** ❌ Collaboration tools facilitate communication between people; they do not manage requirements, tests and defects and the traceability between them.

**The concept.** Test management tools facilitate management of the SDLC, requirements, tests, defects and configuration.

**Why this is correct.** Linking requirements, test cases and defects is management of test artefacts, which the CTFL syllabus assigns to test management tools. Collaboration tools help people communicate, test design tools create tests and data, and DevOps tools run the delivery pipeline; none of them is the category that manages and traces these artefacts.

**How to reason it out**

1. Identify what the team needs: managing and linking requirements, tests and defects.
2. Recall which category manages SDLC artefacts, requirements, tests, defects and configuration.
3. Rule out categories that create tests, run pipelines or support communication.

> **Exam tip:** Requirements, tests, defects and configuration under control: test management tools.

</details>

📖 Learn this topic: [ISTQB CTFL Tool Support for Testing: Test Tool Categories Explained](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-tools-tool-support-for-testing/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

---

[← Back to the CTFL study guide](README.md)
