# Domain 1: Fundamentals of Testing (20%)

This chapter is the vocabulary of the whole syllabus: 8 of the 40 questions. Most items are short classification questions. You get an activity and pick whether it is testing or debugging, verification or validation, an error or a defect or a failure, or which principle, test activity or role it shows. Distractors swap near-twin definitions, so learn the dividing line for each pair, not just the terms.

## 1.1 What is Testing?

- **Testing** = a set of activities to **discover defects** and **evaluate the quality** of software work products. Whatever is being tested is the **test object**. It can be code, a whole system, a requirements specification, a user story or a design.
- Testing is more than running tests. It also covers analysis, design, environment set-up, reviews and reporting. It also has to be planned, managed, estimated, monitored and controlled.
- **Static testing:** nothing executes. It finds **defects** directly (a review of a user story, a linter). **Dynamic testing:** the software runs. It triggers **failures**, and the defects behind them are found afterwards.
- **Verification** checks against the **specified requirements**. **Validation** checks against **users' and stakeholders' needs** in the operational environment. Testing does both.
  - The yardstick decides which one it is, not the technique. A prototype walkthrough with a product owner is validation without execution. Checking a design against requirements is static verification.
  - A system can pass verification and fail validation when the specification itself is wrong or incomplete.
- **Typical test objectives:**
  - evaluating work products (requirements, stories, designs, code)
  - triggering failures and finding defects
  - ensuring required coverage
  - reducing the risk of inadequate quality
  - verifying specified requirements are fulfilled
  - verifying contractual, legal and regulatory compliance
  - providing information for stakeholder decisions
  - building confidence in quality
  - validating that the test object is complete and works as stakeholders expect
- **Not test objectives:** locating or correcting defects (debugging), proving there are no defects (impossible), assigning fixes or setting fix priority (defect/project management), improving the process (QA).
- **Objectives vary with context:** the work product, the test level, the risks, the SDLC and the business context (corporate structure, competition, time to market). Component testing leans to finding defects and coverage. Acceptance testing leans to validation and confidence. Objectives are set during test planning.

| Testing                                                        | Debugging                                |
| -------------------------------------------------------------- | ---------------------------------------- |
| Reveals or reports a problem                                   | Locates, analyses and removes the cause  |
| Triggers failures (dynamic) or finds defects directly (static) | Reproduce → diagnose → fix               |
| Output: information (failures, defects, coverage)              | Output: a corrected work product         |
| Defined by the activity, not the job title                     | Defined by the activity, whoever does it |

- **Debugging after a failure** follows three steps in order: **reproduction** (make it happen again), **diagnosis** (find the root cause and the defect), **fixing** the cause. Reproduction is part of debugging, not testing.
- **Defect found by static testing:** debugging is just removing it. There is nothing to reproduce or diagnose, because the defect and its location are already known.
- **After the fix,** testing resumes:
  - **Confirmation testing** asks whether the original problem is gone. It is preferably done by the person who ran the original test.
  - **Regression testing** asks whether the fix broke anything else.
  - Both are testing, not debugging.
- **Traps:**
  - "Developer steps through code to find why the total is wrong" → debugging, even though a developer is "testing".
  - "Testing proves the software has no defects" is always false.
  - Test monitoring (comparing progress with the plan) and test control (acting on it) are part of testing.

📖 Full lesson: [What Is Testing? CTFL Test Objectives and Testing vs Debugging](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-what-is-testing-objectives-vs-debugging/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 1.2 Why is Testing Necessary?

- Testing helps the project reach its goals within scope, time, quality and budget. It contributes in **four distinct ways**, and a scenario usually points at exactly one:

| Contribution                                  | What it means                                                              | Scenario clue                                  |
| --------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------- |
| Cost-effective defect detection               | Defects are found, then removed by debugging. The quality gain is indirect | Something is found and then fixed              |
| Direct evaluation of quality                  | Results measure the test object at each SDLC stage                         | Results feed a go/no-go or next-stage decision |
| Indirect representation of users              | Testers keep users' needs in view throughout                               | Real users can't take part all the way through |
| Contractual, legal or regulatory requirements | An outside party demands testing or evidence                               | A contract, regulator or safety authority      |

- Testers represent users because involving a representative set of real users throughout is **too costly and suitable users aren't available**. It is not because testers are more objective than users.
- Testing improves quality only **indirectly**. A tester who reports a failure enables the fix but doesn't change the product.
- Any stakeholder with testing skills contributes, for example a business analyst reviewing a requirement.

**QA vs QC**

| Quality assurance (QA)                             | Quality control (QC)                                                  |
| -------------------------------------------------- | --------------------------------------------------------------------- |
| Process-oriented, **preventive**                   | Product-oriented, **corrective**                                      |
| Implementing and improving processes               | Activities that achieve appropriate quality levels                    |
| "A good process gives a good product"              | "Examine the product and correct it"                                  |
| Uses test results as feedback on processes         | Uses test results to get defects fixed                                |
| **Everyone's** responsibility, not a separate team | Testing is a major form; also formal methods, simulation, prototyping |

- Wrong pairings ("process-oriented, corrective") describe neither. Testing is a form of **QC**.
- Fixing everything testing finds is QC working. Changing how the team works because defect data shows a pattern is QA.

**Error → defect → failure**

| Term                | What it is                                             | Example                                           |
| ------------------- | ------------------------------------------------------ | ------------------------------------------------- |
| Error (mistake)     | A human action that produces a wrong result            | Developer forgets a list can be empty             |
| Defect (fault, bug) | A flaw in a work product: doc, code, build file        | `<` coded where the spec says `≤`                 |
| Failure             | An event: the running system doesn't do what it should | The form accepts a past departure date            |
| Root cause          | The situation behind the error                         | Time pressure, complexity, tiredness, no training |

- Defects can sit in documentation, code or supporting work products such as build files. An undetected early defect often spreads into later work products, for example a design defect coded faithfully.
- **A defect does not always cause a failure.** Some defects fail every time, some only in specific conditions (a leap day, one time zone), and some never fail.
- **Environmental conditions** such as radiation or electromagnetic fields can cause defects in firmware. Here no human error is involved, but the chain still runs through a defect.
- **Root cause analysis** runs when a failure occurs or a defect is found. Acting on the root cause (realistic schedules, a simpler interface) prevents _similar_ defects. Debugging fixes only _this_ one.
- **Traps:**
  - A wrong line of code is a defect, never a failure.
  - "Add more checks to catch these defects sooner" acts on detection, not on the root cause.

📖 Full lesson: [CTFL Why Testing Is Necessary: QA vs QC, Errors and Failures](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/ctfl-why-is-testing-necessary/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 1.3 Testing Principles

The objective is K2. You explain the principles and recognise each in a scenario. The numbering is not tested.

| #   | Principle                                               | Core idea                                                                |
| --- | ------------------------------------------------------- | ------------------------------------------------------------------------ |
| 1   | Testing shows the presence, not the absence, of defects | Lowers the probability of undiscovered defects; never proves correctness |
| 2   | Exhaustive testing is impossible                        | Except trivial cases; focus effort instead                               |
| 3   | Early testing saves time and money                      | Defects removed early don't cause derived defects                        |
| 4   | Defects cluster together                                | A few components hold most defects (Pareto)                              |
| 5   | Tests wear out                                          | Repeated unchanged tests stop finding new defects                        |
| 6   | Testing is context dependent                            | No single approach fits every project                                    |
| 7   | Absence-of-defects fallacy                              | Verification alone doesn't make a system successful; validate too        |

- **P1:** no coverage level and no number of passing tests turns into proof. Code that was executed can still hide defects that other data would reveal.
- **P2:** the input and state space is too large, so exhaustive testing is infeasible, not merely expensive. Focus with three tools: **test techniques**, **test case prioritization** and **risk-based testing**.
- **P3:** start **both static and dynamic** testing as early as possible, for example by reviewing stories in refinement or using test-first. P3 is related to shift left (Domain 2).
- **P4:** clusters are **predicted** (complexity, change history) and **observed** (testing, operation). Both feed **risk-based testing**.
- **P5:** this was formerly called the **pesticide paradox**. The fix is to change the tests themselves: modify tests and test data and write new ones.
  - **Exception:** repeating unchanged tests is useful in **automated regression testing**, because its purpose is to show that old behaviour still works.
- **P6:** context covers the domain, risk, regulation, lifecycle, team, technology, time and budget. An approach can be wrong by being too heavy as well as too light.
- **P7:** a system that meets its full specification can still miss user needs or business goals, or be worse than its competitors. The answer is **validation**.
- **Combinations:**
  - Clustering + wear-out: put more effort into the cluster, and keep refreshing those tests.
  - Exhaustive + presence: use techniques and risk to lower risk as far as you can afford.
- **Traps:**
  - P1 vs P7. P1 is about defects ("passing tests don't prove none remain"). P7 is about usefulness ("defect-free to spec ≠ successful").
  - Statements that turn a tendency into an absolute are distortions. Examples: "defects are always in the same module" or "repeating tests is always useless".

📖 Full lesson: [ISTQB CTFL Seven Testing Principles Explained](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-seven-testing-principles/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 1.4 Test Activities, Testware and Test Roles

- **Seven activity groups:** planning, monitoring and control, analysis, design, implementation, execution, completion.
  - They are listed in a logical order but run **iteratively or in parallel**.
  - Monitoring and control runs **throughout**; it isn't a step in the sequence.
  - Which activities a project includes, and how, is decided in planning, based on context.

| Activity       | Core job                                                                                                              | Key outputs (testware)                                                                                                                      |
| -------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| Planning       | Set test objectives; choose the approach within constraints                                                           | Test plan, schedule, **risk register**, entry/exit criteria                                                                                 |
| Monitoring     | Check all activities; compare actual progress with the plan                                                           | Test progress reports, risk information                                                                                                     |
| Control        | Act to meet the objectives                                                                                            | Documented control directives                                                                                                               |
| Analysis       | **What** to test: analyse the test basis, identify features, define and prioritise **test conditions**                | Prioritised test conditions (e.g. acceptance criteria); **defect reports on the test basis**                                                |
| Design         | **How** to test: turn conditions into test cases; identify **coverage items**, test data and environment requirements | Test cases, **test charters**, coverage items, data/environment requirements                                                                |
| Implementation | Create what design specified                                                                                          | Test procedures, suites, automated scripts, test data, execution schedule, environment with stubs/drivers/simulators/service virtualisation |
| Execution      | Run tests, compare actual vs expected, log, analyse anomalies                                                         | Test logs, defect reports                                                                                                                   |
| Completion     | Close out at milestones                                                                                               | Completion report, lessons learned, change requests/backlog items for open defects, archived testware                                       |

- Chain to remember: conditions (analysis) → cases and charters (design) → procedures, suites and scripts (implementation) → logs and defect reports (execution) → completion report.
- **Defect reports appear twice.** Analysis reports defects in the **test basis** (a vague acceptance criterion). Execution reports failures.
- **Completion tasks:** raise change requests for unresolved defects, archive or hand over reusable testware, shut the environment down to an agreed state, capture lessons learned, and issue the completion report.
- **Context factors** shape the strategy, techniques, automation, coverage and documentation/reporting detail:

| Factor                 | Examples                                               |
| ---------------------- | ------------------------------------------------------ |
| Stakeholders           | Needs, expectations, willingness to cooperate          |
| Team members           | Skills, experience, availability, training needs       |
| Business domain        | Criticality, identified risks, market, **regulations** |
| Technical factors      | Type of software, **architecture**, technology         |
| Project constraints    | **Scope, time, budget, resources**                     |
| Organisational factors | Structure, policies, practices                         |
| SDLC                   | Engineering practices, development methods             |
| Tools                  | Availability, usability, compliance                    |

- **Traceability** links test basis ↔ testware ↔ results ↔ defects.
  - Test cases → requirements gives **requirements coverage**.
  - Test results → risks gives **residual risk**.
  - It also supports change impact analysis, test audits, IT governance and clearer progress and completion reports.
- **Roles:**
  - The **test management role** covers planning, monitoring and control, and completion.
  - The **testing role** covers analysis, design, implementation and execution.
  - Roles are tasks, not job titles. In Agile, the team may handle some management tasks. One person can hold both roles.
- **Traps:**
  - Coverage items belong to **design**, not analysis.
  - Design says what data is needed; **implementation** creates it.
  - Monitoring measures; control acts.
  - A business analyst running acceptance tests is performing the testing role.

📖 Full lesson: [ISTQB CTFL Test Activities, Testware, Traceability and Test Roles](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-test-activities-testware-roles/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 1.5 Essential Skills and Good Practices in Testing

| Skill group                                                           | Contributes                                       |
| --------------------------------------------------------------------- | ------------------------------------------------- |
| Testing knowledge (techniques, levels)                                | **Effectiveness**                                 |
| Thoroughness, carefulness, curiosity, attention to detail, methodical | Finding defects, especially **hard-to-find** ones |
| Communication, active listening, team player                          | Working with stakeholders, reporting defects      |
| Analytical, critical and creative thinking                            | **Effectiveness**                                 |
| Technical knowledge (tools, scripting, databases)                     | **Efficiency**                                    |
| Domain knowledge                                                      | Communicating with end users and business reps    |

- Keep testing, technical and domain knowledge apart. Testing knowledge is about testing itself, technical knowledge is about the technology and tools, and domain knowledge is about the business.
- **Communication:** testers are bearers of bad news. **Confirmation bias** makes people resist information that contradicts what they already believe. So report defects objectively and factually (done / expected / happened), keep the report about the product rather than the author, and present testing as a shared contribution.
- **Whole team approach:**
  - It originates from **Extreme Programming (XP)**. Anyone with the skills can do any task, and **everyone is responsible for quality**. The team shares a physical or virtual workspace.
  - **Advantages:** improved team dynamics, enhanced communication and collaboration, and **synergy** from combined skill sets.
  - **Testers in the team** help business reps create acceptance tests, agree test strategy and automation approach with developers, and transfer testing knowledge.
  - **Not always appropriate:** safety-critical systems may need a high level of independence.

| Level of independence | Who tests                                         |
| --------------------- | ------------------------------------------------- |
| None                  | The author                                        |
| Some                  | Peers from the same team                          |
| High                  | Testers outside the team, inside the organisation |
| Very high             | Testers outside the organisation                  |

- **Benefits of independence:**
  - Testers recognise **different kinds** of failures and defects because their backgrounds, perspectives and cognitive biases differ.
  - They can verify, challenge or disprove stakeholders' assumptions.
- **Drawbacks:**
  - **Isolation** from developers (poor collaboration, an adversarial relationship).
  - Developers may **lose their sense of responsibility** for quality.
  - Testers can be seen as a **bottleneck** or blamed for delays.
- **Independence doesn't replace familiarity.** Developers find many defects in their own code efficiently. Most projects use **multiple levels**: developers at component and component integration level, a test team at system and system integration level, business reps at acceptance.
- **Traps:**
  - "More independence is always better" is false.
  - Whole-team advantages come from closeness; independence benefits come from separation. Don't mix the two lists.

📖 Full lesson: [ISTQB CTFL Tester Skills, Whole Team Approach and Independence of Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-tester-skills-whole-team-independence/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

[← Back to the study guide](../README.md)
