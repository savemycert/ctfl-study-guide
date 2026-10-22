# CTFL Commonly Confused Services and Concepts

Side-by-side comparisons of the CTFL services and ideas that exam questions most often set against each other. Each table ends with the one thing to remember.

- [Domain 1: Fundamentals of Testing](#domain-1-fundamentals-of-testing)
- [Domain 2: Testing Throughout the Software Development Lifecycle](#domain-2-testing-throughout-the-software-development-lifecycle)
- [Domain 3: Static Testing](#domain-3-static-testing)
- [Domain 4: Test Analysis and Design](#domain-4-test-analysis-and-design)
- [Domain 5: Managing the Test Activities](#domain-5-managing-the-test-activities)
- [Domain 6: Test Tools](#domain-6-test-tools)

## Domain 1: Fundamentals of Testing

### Testing vs Debugging

|             | Testing                                                     | Debugging                                          |
| ----------- | ----------------------------------------------------------- | -------------------------------------------------- |
| Purpose     | Trigger failures or find defects directly; evaluate quality | Find, analyse and remove the cause of a failure    |
| Steps       | Analysis, design, implementation, execution, reporting      | Reproduce → diagnose → fix                         |
| Output      | Information: failures, defects, coverage                    | A corrected work product                           |
| After a fix | Confirmation and regression testing                         | Ends with the fix                                  |
| Exam cue    | "reveals", "reports", "logs a defect"                       | "locates", "traces the cause", "corrects the code" |

**Remember:** if the activity reveals or reports a problem, it is testing. If it locates or changes the defect, it is debugging, whoever does it.

### Verification vs Validation

|           | Verification                       | Validation                                                    |
| --------- | ---------------------------------- | ------------------------------------------------------------- |
| Yardstick | Specified requirements             | Users' and stakeholders' needs in the operational environment |
| Can be    | Static or dynamic                  | Static or dynamic (a prototype walkthrough counts)            |
| Misses    | Wrong or incomplete specifications | –                                                             |
| Principle | –                                  | The answer to the absence-of-defects fallacy                  |

**Remember:** the yardstick decides it, not the technique. Specification = verification; real needs = validation.

### Error vs Defect vs Failure vs Root cause

|            | Error                                                 | Defect                   | Failure               | Root cause                          |
| ---------- | ----------------------------------------------------- | ------------------------ | --------------------- | ----------------------------------- |
| What it is | A human action                                        | A flaw in a work product | An event at run time  | The situation behind the error      |
| Where      | In what a person did                                  | Docs, code, build files  | In observed behaviour | Time pressure, complexity, training |
| Note       | Not always the origin (environment can cause defects) | May never fail           | Needs execution       | Fixing it prevents similar defects  |

**Remember:** person → error, work product → defect, running system → failure, circumstance → root cause.

### Quality Assurance vs Quality Control

|                     | QA                                | QC                      |
| ------------------- | --------------------------------- | ----------------------- |
| Orientation         | Process                           | Product                 |
| Approach            | Preventive                        | Corrective              |
| Use of test results | Feedback on how processes perform | Get defects fixed       |
| Who                 | Everyone on the project           | Testing is a major form |

**Remember:** QA = process + preventive; QC = product + corrective. Testing is QC.

### Tests Wear Out vs Absence-of-defects Fallacy vs Presence of Defects

|          | Presence, not absence                          | Tests wear out                            | Absence-of-defects fallacy                  |
| -------- | ---------------------------------------------- | ----------------------------------------- | ------------------------------------------- |
| Claim    | Passing tests can't prove there are no defects | Unchanged tests stop finding new defects  | Meeting the spec doesn't mean success       |
| Response | Use techniques and risk to lower residual risk | Change tests and data; write new ones     | Validate, not just verify                   |
| Exam cue | "100% coverage, so no defects remain?"         | "Same suite for years, finds nothing new" | "All requirements pass but users reject it" |

**Remember:** P1 is about defects, P5 is about stale tests (except automated regression), P7 is about usefulness.

### Test Analysis vs Test Design vs Test Implementation

|          | Analysis                                                      | Design                                                                  | Implementation                                                                |
| -------- | ------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Question | What to test?                                                 | How to test?                                                            | Is everything ready to run?                                                   |
| Outputs  | Prioritised test conditions; defect reports on the test basis | Test cases, charters, coverage items, data and environment requirements | Procedures, suites, scripts, test data, execution schedule, built environment |

**Remember:** conditions → cases → procedures. Design specifies the data and environment; implementation creates them.

### Test Monitoring vs Test Control

|        | Monitoring                                            | Control                                       |
| ------ | ----------------------------------------------------- | --------------------------------------------- |
| Does   | Checks activities and compares progress with the plan | Takes action to meet the objectives           |
| Output | Progress reports                                      | Control directives, sometimes an updated plan |

**Remember:** monitoring measures, control acts.

### Whole Team Approach vs Independent Testing

|          | Whole team approach                                  | Independent testing                                        |
| -------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| Based on | Closeness; everyone responsible for quality          | Separation between author and tester                       |
| Gains    | Team dynamics, communication, synergy                | Different defects found; assumptions challenged            |
| Costs    | May lack the independence safety-critical work needs | Isolation, lost developer responsibility, bottleneck blame |

**Remember:** most projects combine both, with multiple levels of independence.

## Domain 2: Testing Throughout the Software Development Lifecycle

### Confirmation Testing vs Regression Testing

|          | Confirmation testing                                      | Regression testing                                               |
| -------- | --------------------------------------------------------- | ---------------------------------------------------------------- |
| Question | Is the original defect gone?                              | Did the change break anything else?                              |
| Trigger  | A defect fix                                              | Any change, including environment upgrades                       |
| Scope    | The fixed defect and its changed code                     | Same component, other components, connected systems, environment |
| Tests    | Previously failed tests, new tests, or reproduction steps | A suite sized by impact analysis; ideal for automation           |

**Remember:** a fix needs both, confirmation first. An environment-only change needs only regression testing.

### Component Integration vs System Integration Testing

|                | Component integration                                | System integration                                        |
| -------------- | ---------------------------------------------------- | --------------------------------------------------------- |
| Interfaces     | Between components inside one system                 | Between the system and other systems or external services |
| Key dependency | Integration strategy (bottom-up, top-down, big-bang) | An environment close to operations                        |
| Timing         | Before system testing                                | After the system itself is integrated                     |

**Remember:** inside the system → component integration; to the outside world → system integration.

### System Testing vs Acceptance Testing

|                 | System testing                          | Acceptance testing                                            |
| --------------- | --------------------------------------- | ------------------------------------------------------------- |
| Focus           | Meets its specifications (verification) | Fits users' business needs; ready to deploy (validation)      |
| Basis           | System requirements, use cases          | Business processes, user requirements, contracts, regulations |
| Who             | Often an independent test team          | Ideally the intended users                                    |
| Non-functional? | Yes                                     | Yes, too                                                      |

**Remember:** "right to spec" is system testing; "right for the people who will use and run it" is acceptance testing.

### Alpha vs Beta Testing

|       | Alpha                        | Beta                        |
| ----- | ---------------------------- | --------------------------- |
| Where | The developer's site         | Users' own locations        |
| Who   | Potential users or customers | Selected users or customers |

**Remember:** both are pre-release user feedback. Location is the only deciding difference.

### Functional vs Non-functional Testing

|           | Functional                                 | Non-functional                                                                                            |
| --------- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| Evaluates | What the system does                       | How well it does it                                                                                       |
| Checks    | Completeness, correctness, appropriateness | ISO/IEC 25010: performance, compatibility, usability, reliability, security, maintainability, portability |
| When      | All levels                                 | All levels; start early                                                                                   |

**Remember:** the same function with a time limit added becomes a non-functional test.

### Black-box vs White-box Testing (as test types)

|           | Black-box                           | White-box                                                     |
| --------- | ----------------------------------- | ------------------------------------------------------------- |
| Basis     | External specifications             | Internal structure: code, architecture, workflows, data flows |
| Objective | Behaviour matches the specification | Coverage of the structure                                     |
| Levels    | All                                 | All (structure isn't only code)                               |

**Remember:** a system tester covering every data flow in an architecture diagram is doing white-box testing.

### TDD vs ATDD vs BDD

|        | TDD                      | ATDD                                       | BDD                                   |
| ------ | ------------------------ | ------------------------------------------ | ------------------------------------- |
| Source | Test cases direct coding | Acceptance criteria                        | Desired behaviour in natural language |
| Form   | Test → code → refactor   | Acceptance tests before that part is built | Given/When/Then, then made executable |

**Remember:** all three are test-first. Look for the refactor cycle (TDD), acceptance criteria (ATDD) or Given/When/Then (BDD).

### Corrective vs Adaptive Maintenance

|         | Corrective                  | Adaptive                                   |
| ------- | --------------------------- | ------------------------------------------ |
| Needs   | A defect in the live system | A change in the environment                |
| Example | Wrong tax rule fixed        | App updated for a new OS permissions model |

**Remember:** the reason decides it. No defect means not corrective, even if it's urgent.

### Modification vs Migration vs Retirement Triggers

|        | Modification                                | Environment upgrade or migration                   | Retirement                            |
| ------ | ------------------------------------------- | -------------------------------------------------- | ------------------------------------- |
| Events | Enhancements, corrective changes, hot fixes | New platform, infrastructure upgrade               | End of life                           |
| Tests  | Changed software plus regression            | New environment, changed software, data conversion | Data archiving; restore and retrieval |

**Remember:** hot fixes are modifications. Data conversion applies when another application's data is migrated in.

## Domain 3: Static Testing

### Static Testing vs Dynamic Testing

|                  | Static testing                          | Dynamic testing                              |
| ---------------- | --------------------------------------- | -------------------------------------------- |
| Execution        | None                                    | The test object runs                         |
| Finds            | Defects directly                        | Failures; defects found by later analysis    |
| Work products    | Executable and non-executable           | Executable only                              |
| Rarely run paths | Found more easily                       | Only paths a test reaches                    |
| Characteristics  | Execution-independent (maintainability) | Execution-dependent (performance efficiency) |

**Remember:** complementary, not alternatives. Static finds what never fails; dynamic measures how it behaves at run time.

### Reviews vs Static Analysis

|               | Reviews                                 | Static analysis                                                      |
| ------------- | --------------------------------------- | -------------------------------------------------------------------- |
| Done by       | People                                  | Tools, against rules                                                 |
| Needs         | A human-readable work product           | A formal structure: code, models, formal-syntax text                 |
| Typical place | Review meetings, refinement             | CI pipelines                                                         |
| Extra value   | Shared understanding among stakeholders | Efficient code-defect detection; maintainability and security checks |

**Remember:** prose gets reviewed; code and models can also be analysed by tools.

### Manager vs Review Leader vs Moderator

|          | Manager                          | Review leader                             | Moderator (facilitator)               |
| -------- | -------------------------------- | ----------------------------------------- | ------------------------------------- |
| Owns     | What is reviewed; staff and time | The review as a whole: who, when, where   | The meeting while it runs             |
| Exam cue | "provides resources"             | "decides who takes part and organises it" | "mediates, keeps time, keeps it safe" |

**Remember:** resources → manager; organisation → review leader; running the meeting → moderator. Recording is the scribe's job.

### Walkthrough vs Technical Review vs Inspection

|              | Walkthrough                                          | Technical review                               | Inspection                                   |
| ------------ | ---------------------------------------------------- | ---------------------------------------------- | -------------------------------------------- |
| Led by       | The author                                           | A moderator                                    | A review leader (not the author)             |
| Main purpose | Many, incl. educating reviewers and generating ideas | Consensus and decisions on a technical problem | Maximum number of anomalies                  |
| Formality    | Not specified                                        | Not specified                                  | Most formal; full process; metrics collected |
| Role rules   | Preparation optional                                 | Technically qualified reviewers                | Author can't be review leader or scribe      |

**Remember:** author teaching → walkthrough; experts deciding → technical review; maximum anomalies with metrics → inspection.

### Individual Review vs Communication and Analysis

|          | Individual review                                    | Communication and analysis                                      |
| -------- | ---------------------------------------------------- | --------------------------------------------------------------- |
| Who      | Each reviewer alone                                  | The group, typically in a review meeting                        |
| Does     | Finds and logs anomalies, recommendations, questions | Decides each anomaly's status, owner and actions; quality level |
| Decides? | No                                                   | Yes                                                             |

**Remember:** an anomaly isn't a defect until communication and analysis says so. Defect reports come in fixing and reporting.

### Planning vs Review Initiation

|      | Planning                                                      | Review initiation                                       |
| ---- | ------------------------------------------------------------- | ------------------------------------------------------- |
| Sets | Scope, purpose, focus, exit criteria, standards, effort, time | Readiness: access, roles understood, materials received |

**Remember:** planning decides what the review is for and when it is done. Initiation makes sure people can start.

## Domain 4: Test Analysis and Design

### Black-box vs White-box vs Experience-based Techniques

|                         | Black-box              | White-box                  | Experience-based                  |
| ----------------------- | ---------------------- | -------------------------- | --------------------------------- |
| Derived from            | Specified behaviour    | Internal structure         | Tester knowledge and experience   |
| Earliest use            | Once the spec exists   | Once design or code exists | Mostly against the running object |
| Survives a refactor?    | Yes                    | No, tests need revision    | Tester adapts                     |
| Coverage items          | Defined, from the spec | Defined, from the code     | Less formal                       |
| Depends on tester skill | Lower                  | Lower                      | High                              |

**Remember:** ask what the tests come from: spec, code or head.

### Equivalence Partitioning vs Boundary Value Analysis

|               | EP                                     | BVA                                       |
| ------------- | -------------------------------------- | ----------------------------------------- |
| Applies to    | Any data element, ordered or unordered | Ordered partitions only                   |
| Coverage item | Each partition (valid and invalid)     | Boundary values (+ neighbours by variant) |
| Finds         | A whole class of values mishandled     | Misplaced or miscoded boundaries          |
| Minimum tests | One per partition                      | Two per internal boundary (2-value)       |

**Remember:** EP picks one value per class; BVA picks the edges. No order, no BVA.

### 2-value vs 3-value BVA

|                    | 2-value                                                 | 3-value                                      |
| ------------------ | ------------------------------------------------------- | -------------------------------------------- |
| Per boundary value | The value + closest neighbour in the adjacent partition | The value + both neighbours                  |
| Valid 10–20        | 9, 10, 20, 21                                           | 9, 10, 11, 19, 20, 21                        |
| Rigour             | Lower                                                   | Higher: catches `==` where `<=` was intended |

**Remember:** 3-value adds the neighbour inside the partition; the 2-value set is always a subset of it.

### Decision Table vs State Transition Testing

|          | Decision table                       | State transition                                            |
| -------- | ------------------------------------ | ----------------------------------------------------------- |
| Models   | Combinations of conditions → actions | Sequences of events → states                                |
| Coverage | Feasible columns                     | States, valid transitions or all transitions                |
| Weakness | Exponential growth with conditions   | Invalid transitions are hidden unless you use a state table |

**Remember:** "which combination" → decision table; "what happens after X then Y" → state transition.

### All States vs Valid Transitions vs All Transitions Coverage

|          | All states | Valid transitions (0-switch) | All transitions                                             |
| -------- | ---------- | ---------------------------- | ----------------------------------------------------------- |
| Items    | States     | Valid transitions            | Every state-table cell (valid exercised, invalid attempted) |
| Subsumes | –          | All states                   | Both others                                                 |
| Use      | Weakest    | Most widely used             | Minimum for mission- and safety-critical software           |

**Remember:** subsumption runs one way only. Attempt one invalid transition per test to avoid defect masking.

### Statement Coverage vs Branch Coverage

|                                   | Statement                                | Branch                                                               |
| --------------------------------- | ---------------------------------------- | -------------------------------------------------------------------- |
| Item                              | Executable statement                     | Transfer of control (conditional and unconditional)                  |
| Catches an IF's empty false side? | No                                       | Yes                                                                  |
| Relationship                      | Subsumed                                 | Subsumes statement coverage                                          |
| Misses                            | Data-dependent defects, untaken outcomes | Data-dependent and path-specific defects, unimplemented requirements |

**Remember:** 100% branch with <100% statement is impossible. The reverse is normal.

### Error Guessing vs Exploratory vs Checklist-based Testing

|            | Error guessing / fault attack                              | Exploratory                                  | Checklist-based                         |
| ---------- | ---------------------------------------------------------- | -------------------------------------------- | --------------------------------------- |
| Works from | Knowledge of likely errors; a list of defects and failures | Learning in the moment, guided by a charter  | A list of test conditions               |
| Telltale   | "This usually breaks…"                                     | Time-box, charter, session sheet, debriefing | Questions checked one by one            |
| Best when  | Known weak spots                                           | Weak specs, time pressure                    | Consistency without detailed test cases |

**Remember:** a fault-attack list targets defects; a checklist covers conditions.

### Scenario-oriented vs Rule-oriented Acceptance Criteria

|      | Scenario-oriented     | Rule-oriented                                      |
| ---- | --------------------- | -------------------------------------------------- |
| Form | Given/When/Then (BDD) | Bullet verification list, or an input→output table |

**Remember:** a table is still rule-oriented. Any custom format is fine if it is well-defined and unambiguous.

### Collaboration-based Approaches vs Test Techniques

|          | Collaboration-based approaches                   | Black-box / white-box / experience-based     |
| -------- | ------------------------------------------------ | -------------------------------------------- |
| Focus    | Avoiding defects through shared understanding    | Detecting defects                            |
| Examples | Collaborative stories, acceptance criteria, ATDD | EP, BVA, branch testing, exploratory testing |

**Remember:** collaboration-based approaches are not a fourth technique category, but techniques can be used inside them.

## Domain 5: Managing the Test Activities

### Entry Criteria vs Exit Criteria vs Acceptance Criteria

|            | Entry criteria                                              | Exit criteria                                               | Acceptance criteria                  |
| ---------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------ |
| Question   | Can we start?                                               | Are we done?                                                | Will stakeholders accept this story? |
| Scope      | An activity or test level                                   | An activity or test level                                   | One user story                       |
| Agile name | Definition of Ready                                         | Definition of Done                                          | –                                    |
| Examples   | Environment ready, test basis available, smoke tests passed | Coverage reached, defects resolved, density below threshold | Given/When/Then or rule lists        |

**Remember:** having what you need = entry; results achieved = exit; one story's conditions = acceptance.

### Metrics-based vs Expert-based Estimation

|      | Ratios                    | Extrapolation                | Wideband Delphi                     | Three-point                          |
| ---- | ------------------------- | ---------------------------- | ----------------------------------- | ------------------------------------ |
| Type | Metrics                   | Metrics                      | Expert                              | Expert                               |
| Data | Own past similar projects | Early data from this project | Isolated estimates, discuss, repeat | a, m, b → (a + 4m + b)/6 ± (b − a)/6 |

**Remember:** past projects → ratios; this project's trend → extrapolation; rounds to consensus → Wideband Delphi (Planning Poker).

### Risk-based vs Coverage-based vs Requirements-based Prioritization

|            | Risk-based            | Coverage-based                             | Requirements-based                            |
| ---------- | --------------------- | ------------------------------------------ | --------------------------------------------- |
| Order from | Risk analysis results | Coverage achieved (or additional coverage) | Stakeholder priorities of traced requirements |

**Remember:** dependencies and resource windows can override any of them.

### Project Risk vs Product Risk

|            | Project risk                                | Product risk                                 |
| ---------- | ------------------------------------------- | -------------------------------------------- |
| Threatens  | Schedule, budget, scope                     | Quality characteristics of the product       |
| Categories | Organisational, people, technical, supplier | ISO/IEC 25010 characteristics                |
| Treated by | Management action                           | Testing and other quality measures           |
| Example    | Scope creep, a supplier goes bankrupt       | Slow response time, a security vulnerability |

**Remember:** ask what is threatened, the project's delivery or the product's behaviour.

### Risk Mitigation vs Acceptance vs Transfer vs Contingency

|         | Mitigation                              | Acceptance                        | Transfer                        | Contingency plan           |
| ------- | --------------------------------------- | --------------------------------- | ------------------------------- | -------------------------- |
| Means   | Reduce the risk level (e.g. by testing) | Record it, take no further action | Move the consequences elsewhere | Prepare for if it occurs   |
| Example | Specialist security testing             | A minor cosmetic risk             | Insurance                       | A standby hosting supplier |

**Remember:** acceptance is a decision, not neglect; the risk stays on the register.

### Risk Monitoring vs Test Monitoring

|        | Risk monitoring                                       | Test monitoring                                  |
| ------ | ----------------------------------------------------- | ------------------------------------------------ |
| Checks | Mitigations work; assessment improves; emerging risks | Test progress against the plan and exit criteria |

**Remember:** same verb, different object.

### Test Progress Report vs Test Completion Report

|         | Progress report                                            | Completion report                                                                         |
| ------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| Purpose | Support ongoing control                                    | Summarise a finished stage                                                                |
| When    | Regularly                                                  | Once, at a milestone (even a cancelled project)                                           |
| Unique  | Testing planned for the next period; new and changed risks | Evaluation against the original plan; unmitigated risks; unfixed defects; lessons learned |
| 29119-3 | "Test status report"                                       | "Test completion report"                                                                  |

**Remember:** progress looks forward to the next period; completion looks back over the whole stage.

### Severity vs Priority

|           | Severity                                         | Priority                       |
| --------- | ------------------------------------------------ | ------------------------------ |
| Measures  | Degree of impact on stakeholders or requirements | Urgency to fix                 |
| Driven by | Consequences                                     | Business timing, release plans |

**Remember:** they vary independently. High severity can be low priority, and the reverse.

### False Positive vs False Negative vs Change Request

|               | False positive                                       | False negative                 | Change request                        |
| ------------- | ---------------------------------------------------- | ------------------------------ | ------------------------------------- |
| What happened | A reported failure with no defect in the test object | A test passed despite a defect | Works as specified, but should change |
| Report?       | Yes, then rejected                                   | No report at all               | Yes, resolved as a change             |

**Remember:** only false positives and change requests arrive as defect reports.

### Duplicate vs Re-opened

|         | Duplicate                                      | Re-opened                                                    |
| ------- | ---------------------------------------------- | ------------------------------------------------------------ |
| Applies | A second report of an already-reported anomaly | The original report, when its fix fails confirmation testing |

**Remember:** duplicate is a new report pointing at an old one; re-opened is the old report coming back.

### Configuration Management vs Defect Management vs Risk Management

|          | Configuration management  | Defect management                    | Risk management           |
| -------- | ------------------------- | ------------------------------------ | ------------------------- |
| Manages  | Versions of work products | Anomalies from discovery to closure  | Project and product risks |
| Question | Which versions were used? | What failed, and what is its status? | What could go wrong?      |

**Remember:** "which version" or "uncontrolled change" is a CM problem.

## Domain 6: Test Tools

### Test Design Tools vs Test Execution and Coverage Tools

|          | Test design and implementation tools        | Test execution and coverage tools               |
| -------- | ------------------------------------------- | ----------------------------------------------- |
| Does     | Generates test cases, test data, procedures | Runs tests, compares results, measures coverage |
| Exam cue | "generates", "derives from a model"         | "runs nightly", "reports branch coverage"       |

**Remember:** coverage is measured while tests run, so it belongs to execution tools.

### Management Tools vs DevOps Tools vs Collaboration Tools

|        | Management tools                                          | DevOps tools                                        | Collaboration tools               |
| ------ | --------------------------------------------------------- | --------------------------------------------------- | --------------------------------- |
| Tracks | Requirements, tests, defects, configuration; traceability | Work through the pipeline: build, integrate, deploy | Conversations and shared findings |

**Remember:** records → management; pipeline → DevOps; talk → collaboration.

### Non-functional Testing Tools vs Scalability and Deployment Tools

|      | Non-functional testing tools                            | Scalability and deployment standardisation tools       |
| ---- | ------------------------------------------------------- | ------------------------------------------------------ |
| Does | Load, performance, security testing beyond manual reach | VMs and containers: identical, disposable environments |

**Remember:** one runs the non-functional test; the other provides where tests run.

### Time Saved vs Consistency (benefits)

|        | Time saved on repetitive work | Fewer simple human errors      |
| ------ | ----------------------------- | ------------------------------ |
| Signal | Effort no longer spent        | Mistakes that no longer happen |

**Remember:** hours saved → time benefit; errors gone → consistency benefit.

### Vendor Dependency vs Open-source Risk

|       | Vendor dependency                                                                            | Open-source risk                                                    |
| ----- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| Cause | A commercial supplier goes out of business, retires or sells the tool, or supports it poorly | The project is abandoned, or components need quite frequent updates |

**Remember:** switching between commercial and open source changes which risks apply. It doesn't remove tool risk.

[← Back to the study guide](README.md)
