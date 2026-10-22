# Domain 3: Static Testing (10%)

Four of the 40 questions. The chapter has two halves. The first is what static testing is and why it is worth doing alongside dynamic testing. The second is how reviews run: five activities, six roles and four review types. Expect quick recall items with qualifiers such as BEST or NOT, plus matching items on roles and review types.

## 3.1 Static Testing Basics

- **Static testing** examines a work product **without executing** the software. It has two forms:
  - **Reviews**: manual, done by people.
  - **Static analysis**: done by tools against rules, with no test cases and no running system.
- If the activity needs the test object to run, it is dynamic testing by definition.
- **Objectives:** improve quality, detect defects, and assess **readability, completeness, correctness, testability and consistency**. Static testing serves **both verification and validation**. Business reps confirming that a spec says what they need is validation.
- **What can be examined:** almost any readable work product.
  - requirements specs, user stories and acceptance criteria
  - product backlog items
  - source code
  - test plans, test cases and test charters
  - project documentation
  - **contracts**
  - models (design, state)
- **The exception:** work products that are hard for humans to interpret and should not be analysed by tools, such as **third-party executable code** where legal or licence terms rule it out.
- **Static analysis needs a formal structure:** code, models, or text with a formal syntax. Prose (a vision statement, a business case) gets reviewed by people instead.
- **Value of static testing:**
  - It evaluates quality and builds confidence in work products before they are used as a basis for further work.
  - It gives the **earliest detection** and fulfils the early-testing principle. A requirement defect is cheapest to fix in the requirement.
  - It finds defects dynamic testing **cannot**: unreachable code, design patterns not implemented as intended, and defects in non-executable work products.
  - It builds **shared understanding** among stakeholders, so involve a wide variety of them. In Agile this happens through example mapping, collaborative story writing and refinement against the Definition of Ready.
- **Cost:** reviews cost effort, but **total project costs are usually much lower** with them.
- **Static analysis** detects code defects more efficiently than dynamic testing, typically giving fewer code defects and lower development effort.
  - It often runs in **CI**.
  - It also evaluates maintainability (complexity) and security (some vulnerabilities).
  - Examples include code analysers, spelling checkers and readability tools.

| Point                   | Static testing                                     | Dynamic testing                                       |
| ----------------------- | -------------------------------------------------- | ----------------------------------------------------- |
| How defects surface     | Found **directly**                                 | Failures first; defects found by later analysis       |
| Work products           | Executable **and** non-executable                  | Executable only                                       |
| Rarely executed paths   | Found more easily                                  | Only paths a test reaches                             |
| Quality characteristics | Not execution-dependent (e.g. **maintainability**) | Execution-dependent (e.g. **performance efficiency**) |

- **Defects easier and cheaper to find statically:**

| Category                           | Examples                                                                                     |
| ---------------------------------- | -------------------------------------------------------------------------------------------- |
| Requirements                       | Inconsistencies, ambiguities, contradictions, omissions, inaccuracies, duplications          |
| Design                             | Inefficient database structures, poor modularisation                                         |
| Certain coding defects             | Undefined values, undeclared variables, unreachable or duplicated code, excessive complexity |
| Deviations from standards          | Naming conventions not followed                                                              |
| Incorrect interface specifications | Mismatched number, type or order of parameters                                               |
| Specific security vulnerabilities  | Buffer overflows                                                                             |
| Gaps in test basis coverage        | Missing tests for an acceptance criterion                                                    |

- **Traps:**
  - "Static testing is verification only" is false.
  - A linter's finding is a **defect**, not a failure.
  - Static and dynamic testing are complementary; neither replaces the other.

📖 Full lesson: [ISTQB CTFL Static Testing Basics: Work Products, Value and Static vs Dynamic Testing](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-static-testing-basics/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

## 3.2 Feedback and Review Process

- **Early and frequent stakeholder feedback:**
  - surfaces quality problems early
  - prevents misunderstandings about requirements
  - gets requirement changes understood and implemented sooner
  - improves the team's understanding of what it is building
  - focuses work on the highest-value, most risk-reducing features
- **Too little involvement** risks a product that misses the stakeholders' original or current vision. The results are costly rework, missed deadlines, blame games, or even project failure.
- **Review process:** five activities, based on **ISO/IEC 20246**. The more formal the review, the more of each activity's tasks are done. A large work product may need several passes.

| Activity                   | What happens                                                                                                                                       |
| -------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| Planning                   | Define scope: purpose, work product, quality characteristics, focus areas, **exit criteria**, supporting info (standards), effort and timeframes   |
| Review initiation          | Everyone has **access**, understands their **role**, and has what they need (e.g. checklists)                                                      |
| Individual review          | Each reviewer works **alone** with a technique (checklist-based, scenario-based); logs anomalies, recommendations and questions                    |
| Communication and analysis | Each anomaly analysed; **status, ownership and actions decided**, typically in a review meeting that also decides the quality level and follow-ups |
| Fixing and reporting       | A **defect report** for every defect; work product accepted once exit criteria are met; results reported                                           |

- **An anomaly is not necessarily a defect.** Its status is decided in communication and analysis, not in individual review.

| Role                    | Responsibility                                                             |
| ----------------------- | -------------------------------------------------------------------------- |
| Manager                 | Decides **what** is reviewed; provides resources (staff, time)             |
| Author                  | Creates the work product and fixes it                                      |
| Moderator (facilitator) | Runs meetings effectively: mediation, time management, a safe environment  |
| Scribe (recorder)       | Collates anomalies; records decisions and new anomalies from the meeting   |
| Reviewer                | Performs reviews: project member, subject matter expert or any stakeholder |
| Review leader           | **Overall** responsibility: who takes part, when and where                 |

- One person can hold several roles, within the rules of the review type.

|                | Informal                                   | Walkthrough                                                                                                                         | Technical review                                                                   | Inspection                                                                                                               |
| -------------- | ------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| Formality      | Least: no defined process or formal output | –                                                                                                                                   | –                                                                                  | **Most**: full generic process                                                                                           |
| Led by         | –                                          | **The author**                                                                                                                      | **A moderator**                                                                    | A review leader who is **not the author**                                                                                |
| Main objective | Detect anomalies                           | Many: evaluate quality, build confidence, **educate reviewers**, gain consensus, generate ideas, motivate authors, detect anomalies | **Consensus and decisions on a technical problem** (plus detecting anomalies etc.) | **Maximum number of anomalies**                                                                                          |
| Notes          | Pair review, quick check                   | Individual preparation optional                                                                                                     | Technically qualified reviewers                                                    | Defined roles; author can't be review leader or scribe; **metrics** collected to improve the SDLC and inspection process |

- **Choosing formality** depends on the SDLC, process maturity, the work product's criticality and complexity, legal or regulatory requirements, and the need for an **audit trail**. Project needs, resources, product risk, domain and culture also matter. One organisation can use several review types, and one work product can get more than one.
- **Success factors:**
  - clear objectives and **measurable exit criteria**
  - never evaluating participants
  - the right review type
  - **small chunks**
  - feedback to authors and stakeholders
  - adequate prep time
  - management support
  - reviews built into the culture
  - training for every participant
  - facilitated meetings
- **Traps:**
  - Manager = resources and what to review. Review leader = the review as a whole. Moderator = the meeting while it runs.
  - The author presenting to teach or gather ideas → walkthrough.
  - Evaluating the people under review is never a valid objective.

📖 Full lesson: [ISTQB CTFL Feedback and Review Process: Activities, Roles, Review Types and Success Factors](https://www.savemycert.com/revision/istqb-certified-tester-foundation-level/istqb-ctfl-review-process-types-roles/?utm_source=github&utm_medium=readme&utm_campaign=ctfl-study-guide)

[← Back to the study guide](../README.md)
