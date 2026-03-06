**AGENTIC PROJECT LAUNCHER**

*Complete Project Plan & Build Specification*

Power Platform \| Copilot Studio \| Dataverse \| Jira REST API

+-----------------------------------+-----------------------------------+
| **Version**                       | **Status**                        |
|                                   |                                   |
| 1.0 --- Initial Release           | Pre-Build / Planning              |
+-----------------------------------+-----------------------------------+

**Table of Contents**

**1. Executive Summary**

The Agentic Project Launcher is an internal Power Platform application
that transforms a single user-written project description into a fully
structured project plan --- complete with a project charter, sprint
backlog, acceptance criteria, stakeholder communications, and a team
coaching plan. A Jira Epic ID may optionally be supplied to pull in real
existing work and push generated stories back.

Five AI agents, each built in Copilot Studio and orchestrated by Power
Automate, execute in strict sequence. Each agent receives the outputs of
the previous agents as context, completes its defined scope of work, and
pauses for a human approval checkpoint before handing off to the next
agent. All data is persisted in Dataverse throughout the lifecycle of
the project.

+-----------------------------------------------------------------------+
| **Design Principle: Sequential Handoff**                              |
|                                                                       |
| Agents do not run in parallel. Each agent completes its full scope,   |
| its output is stored in Dataverse, and a human approves the output    |
| before the next agent is activated. This ensures that downstream      |
| agents always build on validated, correct foundations --- and that    |
| errors do not cascade.                                                |
+-----------------------------------------------------------------------+

**2. Project Goals & Success Criteria**

**2.1 Goals**

-   Allow a user to seed a complete project from a single
    natural-language description

-   Produce a charter, sprint plan, acceptance criteria, communications,
    and coaching plan via AI agents

-   Store all outputs durably in Dataverse with full audit history

-   Optionally integrate with Jira to pull existing stories and push
    AI-generated ones back

-   Support human review and approval at every major agent handoff

-   Provide real-time progress feedback to the user throughout the agent
    chain

**2.2 Success Criteria**

  -------------------------- -------------------------- -----------------
  **Criterion**              **Measure**                **Target**

  Full agent chain completes End-to-end run without     \< 5 minutes
                             manual intervention        total

  User acceptance of outputs User approves outputs      \> 70% first-pass
                             without regeneration       

  Data completeness          All Dataverse tables       100% of required
                             populated per run          fields

  Jira sync accuracy         Stories pushed to Jira     100% parity
                             match generated backlog    

  Error recovery             Failed agent runs flagged  No silent
                             and resumable              failures
  -------------------------- -------------------------- -----------------

**3. Architecture Overview**

The system is organized into four distinct layers. Each layer has a
single, well-defined responsibility. Communication between layers flows
strictly downward --- the user talks to the Canvas App, the Canvas App
triggers Power Automate, Power Automate calls agents, and agents
read/write Dataverse.

  ------------------ -------------------- -------------------------------
  **Layer**          **Technology**       **Responsibility**

  Layer 1 --- User   Power Apps Canvas    Collects project seed data;
  Interface          App                  displays agent outputs and
                                          status; exposes
                                          approval/regenerate actions

  Layer 2 ---        Power Automate Cloud Sequences agent calls, passes
  Orchestration      Flows                context between agents, manages
                                          approvals, writes to Dataverse,
                                          calls Jira REST API

  Layer 3 --- Agents Copilot Studio (x5   Each agent has a scoped system
                     agents)              prompt, performs its defined
                                          work, and returns structured
                                          output

  Layer 4 --- Data   Microsoft Dataverse  Persists all project data,
  Store                                   agent outputs, audit logs,
                                          sprint data, and coaching plans
  ------------------ -------------------- -------------------------------

**3.1 Agent Execution Flow**

The five agents execute in the following strict sequential order. No
agent begins until the previous agent\'s output has been stored in
Dataverse and approved by the user.

  ---------- --------------- -------------------- ------------------------------
  **Step**   **Agent**       **Receives From**    **Produces**

  1          Project Manager User prompt + intake Project charter: goal, scope,
                             form data (+ Jira    milestones, RACI skeleton,
                             Epic metadata if     risks
                             provided)            

  2          Scrum Master    PM charter + Jira    Sprint calendar, user stories
                             child issues (if     with story points, sub-tasks,
                             applicable)          Jira push

  3          QA Analyst      PM charter + full    Acceptance criteria per story,
                             sprint backlog       Definition of Done, UAT plan,
                                                  test coverage matrix

  4          Copywriter      Charter + sprint     Project brief, stakeholder
                             plan + QA artifacts  email, kickoff agenda, Sprint
                                                  1 announcement

  5          Professional    All prior outputs    Team engagement plan, working
             Coach           (full context)       agreements, retro framework,
                                                  risk flags
  ---------- --------------- -------------------- ------------------------------

**4. Intake Form Specification**

The intake form is the first and most important part of the system. The
richer the data collected here, the more accurate and contextually
appropriate every agent\'s output will be. Treat this as the project
briefing that every agent reads.

**4.1 Required Fields**

  ------------------ -------------- ---------------------------------------
  **Field**          **Type**       **Description**

  Project Name       Text (short)   A short identifying name for the
                                    project

  Project            Text (long)    Natural-language description --- the
  Description                       seed for the PM Agent. Should be 2--5
                                    sentences minimum.

  Project Type       Dropdown       Software, Operations, Marketing,
                                    Research, Event, Other

  Team Size          Number         Total headcount assigned to this
                                    project

  Team Roles         Multi-select   e.g., Developer, Designer, BA, PM, QA
                     or text        --- gives agents capacity context

  Timeline / Target  Date picker    Hard deadline or desired go-live; used
  Date                              by Scrum Master for sprint planning

  Estimated Budget   Currency       Used by Coach and PM for risk flagging
                     (optional)     
  ------------------ -------------- ---------------------------------------

**4.2 Optional Fields**

  ------------------ -------------- ---------------------------------------
  **Field**          **Type**       **Description**

  Jira Epic ID       Text           If provided, the Scrum Master pulls
                                    child issues and the flow can push
                                    generated stories back

  Known Constraints  Text (long)    Deadlines, dependencies on other teams,
                                    compliance requirements, etc.

  Stakeholder        Multi-select   Executive, Team, Customer, Board ---
  Audience                          shapes copywriter output tone

  Team Work Mode     Dropdown       In-person, Remote, Hybrid --- informs
                                    Coach working agreements

  Complexity         Dropdown       Small, Medium, Large --- used to
                                    calibrate story count and sprint length
  ------------------ -------------- ---------------------------------------

**5. Dataverse Schema**

All tables should be created in a dedicated Dataverse environment (or a
scoped solution). Every table includes standard Dataverse audit columns
(CreatedOn, ModifiedOn, CreatedBy) in addition to the custom columns
listed below.

**5.1 Projects (apl_Project)**

  ------------------------- --------------- ----------------------------------
  **Column**                **Type**        **Description**

  apl_ProjectId             Autonumber (PK) System-generated unique ID

  apl_Name                  Text            Project name from intake form

  apl_Description           Multiline Text  Full project description from
                                            intake form

  apl_ProjectType           Choice          Software / Operations / Marketing
                                            / Research / Event / Other

  apl_Status                Choice          Draft / Intake / PM_Running /
                                            PM_Review / SM_Running / SM_Review
                                            / QA_Running / QA_Review /
                                            CW_Running / CW_Review /
                                            Coach_Running / Coach_Review /
                                            Complete / Failed

  apl_TeamSize              Whole Number    Number of team members

  apl_TeamRoles             Multiline Text  Comma-separated roles

  apl_TargetDate            Date Only       Project deadline

  apl_EstimatedBudget       Currency        Optional budget figure

  apl_JiraEpicId            Text            Optional Jira Epic ID

  apl_KnownConstraints      Multiline Text  Free-text constraints

  apl_StakeholderAudience   Multiline Text  Audience categories

  apl_WorkMode              Choice          In-person / Remote / Hybrid

  apl_Complexity            Choice          Small / Medium / Large

  apl_CurrentAgentStep      Whole Number    1--5 tracking which agent is
                                            active

  apl_FailedStep            Whole Number    Step number where failure occurred
                                            if Status = Failed

  apl_FailureReason         Multiline Text  Error message from failed agent
                                            call
  ------------------------- --------------- ----------------------------------

**5.2 Project Milestones (apl_Milestone)**

  --------------------- ---------------- ---------------------------------
  **Column**            **Type**         **Description**

  apl_MilestoneId       Autonumber (PK)  System-generated ID

  apl_Project           Lookup →         Parent project
                        apl_Project      

  apl_Title             Text             Milestone name

  apl_TargetDate        Date Only        Target completion date

  apl_Status            Choice           Not Started / In Progress /
                                         Complete
  --------------------- ---------------- ---------------------------------

**5.3 Sprints (apl_Sprint)**

  ---------------------- ---------------- ---------------------------------
  **Column**             **Type**         **Description**

  apl_SprintId           Autonumber (PK)  System-generated ID

  apl_Project            Lookup →         Parent project
                         apl_Project      

  apl_SprintNumber       Whole Number     Sprint sequence (1, 2, 3\...)

  apl_Goal               Multiline Text   Sprint goal statement

  apl_StartDate          Date Only        Sprint start date

  apl_EndDate            Date Only        Sprint end date

  apl_TotalStoryPoints   Whole Number     Sum of story points in sprint

  apl_Status             Choice           Planned / Active / Complete
  ---------------------- ---------------- ---------------------------------

**5.4 User Stories (apl_UserStory)**

  ------------------------ ------------------ -------------------------------
  **Column**               **Type**           **Description**

  apl_UserStoryId          Autonumber (PK)    System-generated ID

  apl_Sprint               Lookup →           Parent sprint
                           apl_Sprint         

  apl_Project              Lookup →           Parent project (for direct
                           apl_Project        queries)

  apl_Title                Text               Story title

  apl_AsA                  Text               As a \[role\]\...

  apl_IWantTo              Multiline Text     I want to \[action\]\...

  apl_SoThat               Multiline Text     So that \[benefit\]\...

  apl_StoryPoints          Whole Number       Estimated story points

  apl_AcceptanceCriteria   Multiline Text     Generated by QA Agent ---
                                              Given/When/Then format

  apl_JiraIssueKey         Text               Populated if story was pushed
                                              to Jira

  apl_Status               Choice             Backlog / In Progress / Done
  ------------------------ ------------------ -------------------------------

**5.5 Communication Assets (apl_CommunicationAsset)**

  --------------------- ---------------- ---------------------------------
  **Column**            **Type**         **Description**

  apl_AssetId           Autonumber (PK)  System-generated ID

  apl_Project           Lookup →         Parent project
                        apl_Project      

  apl_Type              Choice           ProjectBrief / StakeholderEmail /
                                         KickoffAgenda /
                                         SprintAnnouncement

  apl_Audience          Text             Intended audience

  apl_Content           Multiline Text   Full text content of the
                                         communication

  apl_ApprovedOn        DateTime         Date the user approved this asset
  --------------------- ---------------- ---------------------------------

**5.6 Coaching Plans (apl_CoachingPlan)**

  ----------------------- ---------------- ---------------------------------
  **Column**              **Type**         **Description**

  apl_CoachingPlanId      Autonumber (PK)  System-generated ID

  apl_Project             Lookup →         Parent project
                          apl_Project      

  apl_EngagementPlan      Multiline Text   Full team engagement strategy

  apl_WorkingAgreements   Multiline Text   Proposed team working norms

  apl_RetroFramework      Multiline Text   Retrospective structure for first
                                           sprints

  apl_RiskFlags           Multiline Text   Coach-identified team dynamics
                                           and risk areas

  apl_DefinitionOfDone    Multiline Text   Project-level Definition of Done
  ----------------------- ---------------- ---------------------------------

**5.7 Agent Audit Log (apl_AgentLog)**

  ------------------------ ---------------- ---------------------------------
  **Column**               **Type**         **Description**

  apl_LogId                Autonumber (PK)  System-generated ID

  apl_Project              Lookup →         Parent project
                           apl_Project      

  apl_AgentName            Text             PM / ScrumMaster / QA /
                                            Copywriter / Coach

  apl_AgentStep            Whole Number     Step number 1--5

  apl_InputContext         Multiline Text   Full context string passed to
                                            agent

  apl_RawOutput            Multiline Text   Full raw text returned by agent

  apl_RunTimestamp         DateTime         When the agent was called

  apl_RunDurationSeconds   Whole Number     How long the agent took

  apl_Outcome              Choice           Success / Failed / Regenerated

  apl_UserApprovedOn       DateTime         When the user approved this
                                            output

  apl_RegenerationCount    Whole Number     How many times this step was
                                            regenerated (max 3)
  ------------------------ ---------------- ---------------------------------

**5.8 QA Artifacts (apl_QaArtifact)**

  --------------------- ---------------- ---------------------------------
  **Column**            **Type**         **Description**

  apl_QaArtifactId      Autonumber (PK)  System-generated ID

  apl_Project           Lookup →         Parent project
                        apl_Project      

  apl_Type              Choice           TestCase / UatCriteria /
                                         DefinitionOfDone /
                                         TestCoverageMatrix

  apl_LinkedStory       Lookup →         Associated story, if test case
                        apl_UserStory    level
                        (nullable)       

  apl_Content           Multiline Text   Full text of artifact
  --------------------- ---------------- ---------------------------------

**6. Agent Specifications**

Each agent is a Copilot Studio agent with a fixed system prompt, a
single conversation topic, and one or more Power Automate actions.
Agents do not retain memory between runs --- all context is injected at
call time by the orchestration flow.

+-----------------------------------------------------------------------+
| **🗂️ Agent 1: Project Manager**                                       |
+-----------------------------------------------------------------------+
| **TRIGGER**                                                           |
|                                                                       |
| Receives the completed intake form data plus any Jira Epic metadata.  |
| This is always the first agent in the chain and runs immediately      |
| after the user submits the intake form.                               |
|                                                                       |
| **RESPONSIBILITIES**                                                  |
|                                                                       |
| -   Analyze the project description and classify the project type,    |
|     complexity, and primary risk areas                                |
|                                                                       |
| -   Write a formal Project Charter including: project goal statement, |
|     scope definition, out-of-scope items, and 3--6 measurable success |
|     criteria                                                          |
|                                                                       |
| -   Identify 3--7 major milestones with estimated target dates        |
|     relative to the provided deadline                                 |
|                                                                       |
| -   Produce a RACI skeleton (Responsible / Accountable / Consulted /  |
|     Informed) for the key workstreams identified                      |
|                                                                       |
| -   List the top 3--5 project risks with an initial risk rating (High |
|     / Medium / Low)                                                   |
|                                                                       |
| -   Output everything as structured JSON so the orchestration flow    |
|     can parse and store each component in Dataverse separately        |
|                                                                       |
| **DATAVERSE OUTPUT**                                                  |
|                                                                       |
| *apl_Project (charter fields updated), apl_Milestone (one record per  |
| milestone), apl_AgentLog (step 1)*                                    |
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **🏃 Agent 2: Scrum Master**                                          |
+-----------------------------------------------------------------------+
| **TRIGGER**                                                           |
|                                                                       |
| Receives the approved PM charter plus any Jira child issue data       |
| (titles, descriptions, priorities). Runs only after the user has      |
| approved Agent 1\'s output.                                           |
|                                                                       |
| **RESPONSIBILITIES**                                                  |
|                                                                       |
| -   Decompose milestones into a full sprint-by-sprint backlog of user |
|     stories in \'As a / I want to / So that\' format                  |
|                                                                       |
| -   Assign story point estimates (Fibonacci: 1, 2, 3, 5, 8, 13) to    |
|     each story based on complexity                                    |
|                                                                       |
| -   Group stories into sprints with realistic capacity given team     |
|     size and roles from intake; never exceed 80% of team capacity per |
|     sprint                                                            |
|                                                                       |
| -   Produce a sprint calendar with start date, end date, and a        |
|     single-sentence sprint goal for each sprint                       |
|                                                                       |
| -   If a Jira Epic ID was provided, incorporate existing child issues |
|     into the backlog before generating new stories --- do not         |
|     duplicate                                                         |
|                                                                       |
| -   Format backlog as structured JSON so the orchestration flow can   |
|     push each story to Jira individually via REST API                 |
|                                                                       |
| **DATAVERSE OUTPUT**                                                  |
|                                                                       |
| *apl_Sprint (one record per sprint), apl_UserStory (one record per    |
| story), apl_AgentLog (step 2), Jira REST API (POST /issue per story)* |
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **🧪 Agent 3: QA Analyst**                                            |
+-----------------------------------------------------------------------+
| **TRIGGER**                                                           |
|                                                                       |
| Receives the approved PM charter and the full approved sprint         |
| backlog. Runs only after the user has approved Agent 2\'s output.     |
| This agent runs before the Copywriter so that acceptance criteria are |
| complete before communications are drafted.                           |
|                                                                       |
| **RESPONSIBILITIES**                                                  |
|                                                                       |
| -   Write Given/When/Then acceptance criteria for every user story in |
|     the backlog                                                       |
|                                                                       |
| -   Produce a project-level Definition of Done (the standard that ALL |
|     stories must meet before a sprint is considered complete)         |
|                                                                       |
| -   Write a UAT (User Acceptance Testing) plan: who tests, what they  |
|     test, and how pass/fail is determined                             |
|                                                                       |
| -   Generate a Test Coverage Matrix mapping each milestone to the     |
|     stories and acceptance criteria that validate it                  |
|                                                                       |
| -   Flag any stories that appear ambiguous, untestable, or missing    |
|     key detail --- these become action items for the team             |
|                                                                       |
| **DATAVERSE OUTPUT**                                                  |
|                                                                       |
| *apl_UserStory (apl_AcceptanceCriteria field updated per story),      |
| apl_QaArtifact (Definition of Done, UAT plan, Test Coverage Matrix),  |
| apl_AgentLog (step 3)*                                                |
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **✍️ Agent 4: Copywriter**                                            |
+-----------------------------------------------------------------------+
| **TRIGGER**                                                           |
|                                                                       |
| Receives the approved charter, approved sprint backlog (with          |
| acceptance criteria), and the selected stakeholder audience from the  |
| intake form. Runs only after the user has approved Agent 3\'s output. |
|                                                                       |
| **RESPONSIBILITIES**                                                  |
|                                                                       |
| -   Write a 1-page Project Brief suitable for executive stakeholders  |
|     --- goal, approach, timeline, expected outcomes                   |
|                                                                       |
| -   Draft a Stakeholder Announcement email announcing the project and |
|     inviting engagement or awareness                                  |
|                                                                       |
| -   Create a Team Kickoff Meeting Agenda (with estimated time blocks  |
|     for each section)                                                 |
|                                                                       |
| -   Write a Sprint 1 Launch Communication that the team can use to    |
|     align on what is being built and why in the first sprint          |
|                                                                       |
| -   Adjust tone and detail level based on the stakeholder audience    |
|     provided in the intake form (Executive = high-level; Team =       |
|     detailed)                                                         |
|                                                                       |
| **DATAVERSE OUTPUT**                                                  |
|                                                                       |
| *apl_CommunicationAsset (one record per asset type: ProjectBrief,     |
| StakeholderEmail, KickoffAgenda, SprintAnnouncement), apl_AgentLog    |
| (step 4)*                                                             |
+-----------------------------------------------------------------------+

+-----------------------------------------------------------------------+
| **🧭 Agent 5: Professional Coach**                                    |
+-----------------------------------------------------------------------+
| **TRIGGER**                                                           |
|                                                                       |
| Receives all prior outputs --- the full charter, sprint plan,         |
| acceptance criteria, and communications. This agent sees the complete |
| picture and produces the human engagement layer. Runs only after the  |
| user has approved Agent 4\'s output.                                  |
|                                                                       |
| **RESPONSIBILITIES**                                                  |
|                                                                       |
| -   Draft a Team Engagement Plan covering how the team will be led,   |
|     motivated, and kept aligned throughout the project                |
|                                                                       |
| -   Propose Working Agreements tailored to the team\'s size, work     |
|     mode (remote/in-person/hybrid), and project type                  |
|                                                                       |
| -   Design a Retrospective Framework for the first 3 sprints,         |
|     including specific prompts for each retrospective                 |
|                                                                       |
| -   Write a Sprint Zero agenda --- the critical pre-sprint alignment  |
|     session before Sprint 1 begins                                    |
|                                                                       |
| -   Identify and flag team dynamics risks: over-reliance on one       |
|     person, skill gaps relative to sprint scope, timeline pressure    |
|     indicators                                                        |
|                                                                       |
| -   Recommend a check-in cadence (standups, 1:1s, health checks)      |
|     appropriate to the team context                                   |
|                                                                       |
| **DATAVERSE OUTPUT**                                                  |
|                                                                       |
| *apl_CoachingPlan (one record), apl_AgentLog (step 5)*                |
+-----------------------------------------------------------------------+

**7. Power Automate Flow Design**

**7.1 Flow Architecture**

There are four flows in total. They are designed to be modular so that
individual flows can be tested and debugged independently.

  ------------------- ---------------- ----------------------------------
  **Flow Name**       **Trigger**      **Responsibility**

  APL-01: Project     Power Apps       Creates Project record, calls Jira
  Intake              button press     API (if Epic ID present), triggers
                                       PM Agent, stores output, sends
                                       approval request

  APL-02: Agent       HTTP (called by  Generic reusable flow: receives
  Handoff             each approval)   Step number + Project ID, calls
                                       correct agent, stores output,
                                       sends next approval

  APL-03: Jira Sync   Called by APL-02 Loops through apl_UserStory
                      after Scrum      records and POSTs each to Jira;
                      Master step      updates records with returned Jira
                                       Issue Key

  APL-04:             Called by any    Sends Teams adaptive card or email
  Notification        flow on error or to user with status, output
                      completion       preview, and action buttons
  ------------------- ---------------- ----------------------------------

**7.2 Sequential Flow Logic (APL-01 & APL-02)**

The following is the step-by-step logic for the agent orchestration:

1.  User submits intake form in Canvas App. Power Apps calls APL-01 with
    all form values.

2.  APL-01 creates apl_Project record with Status = \'Intake\' and all
    intake fields.

3.  If Jira Epic ID is present: HTTP GET to Jira API to fetch epic
    metadata and child issues. Store as JSON in a flow variable.

4.  Build the PM Agent context string: combine intake fields + Jira data
    (if present) into a formatted prompt.

5.  Call PM Agent (Copilot Studio action). Set Project Status =
    \'PM_Running\'. Log start time.

6.  On success: parse agent JSON output. Create apl_Milestone records.
    Update apl_Project charter fields. Write apl_AgentLog (Step 1,
    Outcome = Success). Set Status = \'PM_Review\'.

7.  Send approval notification to user (Teams adaptive card with charter
    summary + Approve / Regenerate buttons).

8.  Wait for user response. If Regenerate: increment
    apl_AgentLog.apl_RegenerationCount. If count \>= 3, set Status =
    \'Failed\' and alert user. Otherwise repeat from step 4.

9.  If Approved: call APL-02 with ProjectId and Step = 2 (Scrum Master).

10. APL-02 repeats this pattern for Steps 2 through 5 --- fetch prior
    outputs from Dataverse, build context, call agent, store output,
    send approval, wait, continue.

11. After Step 5 (Coach) is approved: Set Project Status = \'Complete\'.
    Send completion notification with full summary.

**7.3 Error Handling**

+-----------------------------------------------------------------------+
| **Error Handling Principle**                                          |
|                                                                       |
| No agent failure is ever silent. Every try/catch scope updates the    |
| Project Status field, writes to AgentLog with Outcome = Failed and    |
| the error message, and triggers APL-04 to notify the user. The user   |
| then has options to retry from the failed step or contact support.    |
+-----------------------------------------------------------------------+

  --------------------------- -------------------------------------------
  **Failure Scenario**        **System Response**

  Agent call times out        Retry once after 30 seconds. If second
                              attempt fails: set Status = Failed, log
                              error, notify user.

  Agent returns malformed     Attempt partial parse. Log raw output to
  JSON                        apl_AgentLog.apl_RawOutput. Set Status =
                              Failed. Notify user with raw output
                              visible.

  Jira API returns 401/403    Skip Jira steps gracefully. Continue agent
                              chain. Notify user that Jira sync was
                              skipped and requires token check.

  Jira API returns 429 (rate  Wait 10 seconds, retry. If still fails:
  limit)                      skip and notify.

  User regenerates 3+ times   Lock regeneration. Set Status = Failed.
  on same step                Recommend human review.

  Approval wait exceeds 72    Send reminder notification. After 96 hours,
  hours                       expire and set Status = Failed with reason
                              \'Approval timeout\'.
  --------------------------- -------------------------------------------

**8. Build Phases & Task Breakdown**

The project is structured into nine build phases. Each phase builds on
the last and produces a testable, deployable increment. Estimated
durations assume a single part-time citizen developer working alongside
standard day job responsibilities.

+-------------------------------------------------+---------------------+
| Phase 1                                         | 🗓 Weeks 1--2        |
|                                                 |                     |
| **Foundation --- Environment, Schema &          |                     |
| Skeleton**                                      |                     |
+-------------------------------------------------+---------------------+

This phase establishes the foundation everything else depends on. No
agents, no flows --- just the data architecture and the shell of the
app.

**Tasks**

-   Provision a dedicated Power Platform environment (or solution) for
    the project

-   Create all Dataverse tables and columns as specified in Section 5

-   Configure table relationships and lookup columns

-   Set row-level security roles: Project Owner (full CRUD), Team Member
    (read), Admin (full)

-   Build the Canvas App shell with two screens: Intake Form and Project
    Dashboard

-   Intake Form: all required and optional fields from Section 4;
    validation rules on required fields

-   Project Dashboard: read-only display of Project Status and a
    placeholder area for agent outputs

-   Wire the Launch Project button to a test flow that only creates the
    Project record

-   Verify Dataverse records are created correctly end-to-end

**Done When**

-   All Dataverse tables exist with correct columns and relationships

-   Intake form submits and creates a Project record with Status =
    \'Intake\'

-   Canvas App is accessible and functional with no agent logic wired
    yet

+-------------------------------------------------+---------------------+
| Phase 2                                         | 🗓 Weeks 3--4        |
|                                                 |                     |
| **PM Agent --- Charter & Milestones**           |                     |
+-------------------------------------------------+---------------------+

Build and wire the first agent. This phase validates the full
agent-call-to-Dataverse pipeline so subsequent agents can follow the
same pattern.

**Tasks**

-   Create the PM Agent in Copilot Studio with its system prompt

-   System prompt must specify: persona, output format (JSON schema),
    required fields, handling of ambiguous input

-   Test the agent in isolation with 3--5 different project descriptions
    to validate output quality

-   Build APL-01 flow: intake trigger → Project record creation → Jira
    API call (basic) → PM Agent call

-   Implement JSON parsing and Dataverse write logic for charter fields
    and apl_Milestone records

-   Implement apl_AgentLog write for Step 1

-   Build basic Teams adaptive card notification with charter summary

-   Implement Approve / Regenerate response handling

-   Update Project Status field through all PM-related states

-   Test full flow end-to-end with approval and regeneration paths

**Done When**

-   User submits intake form → PM Agent runs → Charter appears in
    Dataverse → User gets Teams card → Approval/Regeneration works

+-------------------------------------------------+---------------------+
| Phase 3                                         | 🗓 Weeks 5--6        |
|                                                 |                     |
| **Scrum Master Agent --- Sprint Backlog**       |                     |
+-------------------------------------------------+---------------------+

Extend the chain to the second agent. This phase also introduces the
Jira push capability, which is the most technically complex integration
in the system.

**Tasks**

-   Create Scrum Master Agent in Copilot Studio with its system prompt

-   System prompt must include: how to handle Jira existing issues
    (dedup logic), Fibonacci story points, capacity rules

-   Build APL-02 flow skeleton --- generic agent handoff flow
    parameterized by step number

-   Wire PM approval response to trigger APL-02 with Step = 2

-   Implement context builder for Step 2: fetch charter + milestones
    from Dataverse + inject as prompt context

-   Parse Scrum Master JSON output and create apl_Sprint and
    apl_UserStory records

-   Build APL-03 Jira Sync flow: loop through apl_UserStory → POST to
    Jira /issue endpoint → write returned Issue Key back to record

-   Store Jira API credentials as environment variables (never
    hardcoded)

-   Implement Teams approval card for Scrum Master output with sprint
    summary

**Done When**

-   Scrum Master runs after PM approval → Sprints and Stories land in
    Dataverse → Stories (optionally) appear in Jira → User gets Teams
    approval card

+-------------------------------------------------+---------------------+
| Phase 4                                         | 🗓 Weeks 7--8        |
|                                                 |                     |
| **QA Agent --- Acceptance Criteria & Test       |                     |
| Artifacts**                                     |                     |
+-------------------------------------------------+---------------------+

This phase closes the quality gap identified in pre-build review. The QA
Agent runs third, ensuring acceptance criteria are in place before any
communications are drafted.

**Tasks**

-   Create QA Agent in Copilot Studio with its system prompt

-   System prompt must include: Given/When/Then format requirement,
    Definition of Done standard, UAT structure

-   Wire Scrum Master approval to trigger APL-02 with Step = 3

-   Build context string for QA Agent: fetch charter + all user stories
    from Dataverse

-   Implement output parsing: update each apl_UserStory record with
    acceptance criteria (loop)

-   Create apl_QaArtifact records for Definition of Done, UAT Plan, and
    Test Coverage Matrix

-   Add ambiguous story flag logic: if QA Agent flags a story, add a
    note field on that record

-   Build Teams approval card for QA output showing Definition of Done
    and story count with criteria

**Done When**

-   Every user story in Dataverse has acceptance criteria → QA artifacts
    exist → User approves QA output before chain continues

+-------------------------------------------------+---------------------+
| Phase 5                                         | 🗓 Weeks 9--10       |
|                                                 |                     |
| **Copywriter Agent --- Communications**         |                     |
+-------------------------------------------------+---------------------+

**Tasks**

-   Create Copywriter Agent in Copilot Studio with its system prompt

-   System prompt must reference audience variable: adjust formality and
    detail by audience type

-   Wire QA approval to trigger APL-02 with Step = 4

-   Build context string: charter + sprint summary + audience from
    intake form

-   Parse Copywriter output and create 4 apl_CommunicationAsset records

-   Display communication assets in Canvas App Project Dashboard in a
    tabbed or scrollable layout

-   Add copy-to-clipboard action on each communication asset in the
    Canvas App

-   Build Teams approval card with preview of the Project Brief

**Done When**

-   All four communication assets exist in Dataverse → Visible and
    copyable in Canvas App → User approves

+-------------------------------------------------+---------------------+
| Phase 6                                         | 🗓 Weeks 11--12      |
|                                                 |                     |
| **Coach Agent --- Engagement & Working          |                     |
| Agreements**                                    |                     |
+-------------------------------------------------+---------------------+

**Tasks**

-   Create Coach Agent in Copilot Studio with its system prompt

-   System prompt must include: work mode variable, team size, role
    diversity --- to personalize working agreements

-   Wire Copywriter approval to trigger APL-02 with Step = 5

-   Build context string: all prior outputs summarized (full context,
    not truncated)

-   If total context length approaches Copilot Studio limits, implement
    a summarization pre-step

-   Parse Coach output and create apl_CoachingPlan record

-   On Coach approval: set Project Status = \'Complete\', trigger APL-04
    completion notification

-   Completion notification to include: summary of all 5 agent outputs,
    link to project in Canvas App

**Done When**

-   Coaching plan exists in Dataverse → Project Status = Complete → User
    receives full completion summary

+-------------------------------------------------+---------------------+
| Phase 7                                         | 🗓 Weeks 13--14      |
|                                                 |                     |
| **Canvas App --- Full Project Dashboard**       |                     |
+-------------------------------------------------+---------------------+

Up to this point the Canvas App has been minimal. This phase builds it
out into a proper project view.

**Dashboard Screens**

-   Home Screen: list of all Projects with status badge and last-updated
    timestamp

-   Project Detail Screen: tabbed layout --- Charter \| Sprints \|
    Stories \| QA \| Comms \| Coaching

-   Charter Tab: PM output --- goal, scope, milestones, RACI, risks

-   Sprints Tab: sprint cards with goal, dates, story count, total
    points

-   Stories Tab: gallery of user stories filterable by sprint; each
    story shows acceptance criteria

-   QA Tab: Definition of Done, UAT plan, test coverage matrix, flagged
    stories

-   Comms Tab: tabbed view of all 4 communication assets with
    copy-to-clipboard

-   Coaching Tab: engagement plan, working agreements, retro framework,
    risk flags

-   Status Banner: persistent status indicator showing current project
    step and any errors

-   Action Bar: Approve / Regenerate buttons (visible only when project
    is in a Review state)

**Done When**

-   All agent outputs are visible and navigable in the Canvas App
    without opening Dataverse directly

+-------------------------------------------------+---------------------+
| Phase 8                                         | 🗓 Weeks 15--16      |
|                                                 |                     |
| **Error Handling, Logging & Notifications**     |                     |
+-------------------------------------------------+---------------------+

This phase hardens the system. Happy-path flows are built in earlier
phases; this phase handles everything that can go wrong.

**Tasks**

-   Wrap all agent calls in Power Automate try/catch (Configure run
    after) scopes

-   On failure: update apl_Project.apl_Status to \'Failed\', write
    apl_AgentLog with Outcome = Failed, trigger APL-04

-   Implement regeneration counter: read
    apl_AgentLog.apl_RegenerationCount before regenerating; block at 3

-   Build APL-04 Notification flow with conditional logic: completion
    card vs error card vs reminder card

-   Add approval timeout logic: if approval not received in 72 hours,
    send reminder; 96-hour hard expire

-   Add progress indicator in Canvas App: show step-by-step completion
    checkmarks updated in real time via Dataverse refresh

-   Test all failure scenarios listed in Section 7.3 manually

**Done When**

-   Every failure scenario produces a notification and a clear status in
    Dataverse --- no silent failures

+-------------------------------------------------+---------------------+
| Phase 9                                         | 🗓 Weeks 17--19      |
|                                                 |                     |
| **Testing, QA Sign-off & Deployment**           |                     |
+-------------------------------------------------+---------------------+

**Testing Plan**

-   Unit test each agent in isolation: 5 varied project descriptions per
    agent, review output quality

-   Integration test full chain: run end-to-end with approval at each
    step, verify all Dataverse records

-   Error path testing: simulate timeouts, bad JSON, Jira 401, and
    approval timeout scenarios

-   Capacity testing: run 3 simultaneous project launches and verify no
    data cross-contamination

-   UAT: have 2--3 internal users complete a full project launch with no
    guidance and provide feedback

-   Accessibility check: Canvas App controls meet WCAG 2.1 AA standards

**Deployment Checklist**

-   Move all environment variables to target environment (Production or
    Production-like)

-   Confirm Jira API token has correct scope (read epic, create issue)

-   Confirm Copilot Studio agents are published and accessible from
    Power Automate

-   Confirm Dataverse security roles are applied correctly to all tables

-   Share Canvas App with intended user group

-   Run one final end-to-end smoke test in production environment

-   Document known limitations and edge cases for the first release

**9. Timeline Summary**

  ----------- ------------------------------ ----------- --------------------------
  **Phase**   **Description**                **Weeks**   **Key Deliverable**

  1           Foundation --- Environment,    1--2        All Dataverse tables +
              Schema & App Shell                         working intake form

  2           PM Agent                       3--4        First agent runs and
                                                         stores charter in
                                                         Dataverse

  3           Scrum Master Agent + Jira Sync 5--6        Sprint backlog in
                                                         Dataverse; stories in Jira

  4           QA Agent                       7--8        Acceptance criteria on all
                                                         stories; QA artifacts

  5           Copywriter Agent               9--10       All 4 communication assets
                                                         in Dataverse

  6           Coach Agent                    11--12      Coaching plan; project
                                                         marked Complete

  7           Canvas App --- Full Dashboard  13--14      All outputs viewable in
                                                         Canvas App

  8           Error Handling & Notifications 15--16      No silent failures; full
                                                         observability

  9           Testing & Deployment           17--19      Production-ready system
  ----------- ------------------------------ ----------- --------------------------

+-----------------------------------------------------------------------+
| **Total Estimated Build Time**                                        |
|                                                                       |
| 19 weeks (approximately 5 months) at part-time citizen developer      |
| pace. Phases 2--6 can each be compressed if more time is available    |
| per week, as each follows the same agent-to-Dataverse pattern         |
| established in Phase 2.                                               |
+-----------------------------------------------------------------------+

**10. Risk Register**

  --------------------- ---------------- ------------ ----------------------------------
  **Risk**              **Likelihood**   **Impact**   **Mitigation**

  Copilot Studio        Medium           High         Model usage per project run during
  message credits                                     Phase 2 testing. Set a budget
  exhausted by heavy                                  alert. Consider agent
  usage                                               consolidation if cost is too high.

  Agent output quality  High             Medium       Maintain a test library of 10+
  is inconsistent                                     diverse project prompts. Run
  across project types                                regression tests after any system
                                                      prompt change.

  Jira API token        Medium           Low          Store token in Environment
  expires or is revoked                               Variable with expiry
                                                      documentation. Graceful skip logic
                                                      already built into error handling.

  Context window limits Medium           High         Build a summarization pre-step in
  hit as project                                      Phase 6. Monitor token usage in
  complexity grows                                    agent logs.

  Dataverse environment Low              High         Verify storage allocation and
  capacity or licensing                               per-user license coverage in Phase
  issues                                              1 before building.

  User adoption ---     Medium           Medium       Keep approval cards concise and
  team skips approval                                 mobile-friendly. Provide a Dismiss
  checkpoints                                         (accept without reading) option
                                                      for low-stakes runs.

  Flow timeout on long  Low              High         Use async flow pattern (do not
  agent runs                                          wait for agent inline). Poll for
                                                      completion instead.
  --------------------- ---------------- ------------ ----------------------------------

**11. Dependency Map**

  --------------------- ---------------- --------------- -----------------------
  **Dependency**        **Type**         **Owner**       **Required By**

  Power Platform        Infrastructure   Power Platform  Phase 1
  Environment                            Admin           
  (non-default)                                          

  Dataverse capacity    Infrastructure   Power Platform  Phase 1
  allocation                             Admin           

  Copilot Studio        License          IT /            Phase 2
  license (per-agent or                  Procurement     
  tenant)                                                

  Teams connector       Configuration    M365 Admin      Phase 2
  enabled in Power                                       
  Automate                                               

  Jira API token with   Credential       Project Owner / Phase 3
  read/write scope                       Jira Admin      

  Jira base URL and     Configuration    Jira Admin      Phase 3
  project key                                            

  Power Apps per-user   License          IT /            Phase 7
  or per-app license                     Procurement     
  for end users                                          

  Azure Key Vault       Infrastructure   Azure Admin     Phase 3 (optional)
  (optional, for secret                                  
  storage)                                               
  --------------------- ---------------- --------------- -----------------------

**12. Open Decisions**

The following design decisions should be made before or during Phase 1
to avoid rework:

  ------------------ ------------------- ---------------------------------
  **Decision**       **Options**         **Recommendation**

  Approval delivery  Teams adaptive card Teams adaptive card --- fastest
  channel            vs Email vs Canvas  response path; integrates
                     App in-app          approval actions natively

  Jira push timing   Push all stories at Push per-story with error
                     once vs push        handling per story so partial
                     per-story in loop   success is possible

  Context            Full prior outputs  Rolling summary --- pass a
  summarization      vs rolling summary  structured summary object, not
  strategy           vs Dataverse field  raw text, to avoid token bloat
                     select              

  Secret storage for Environment         Environment Variable for Phase 3;
  Jira token         Variable vs Azure   migrate to Key Vault before
                     Key Vault vs manual production
                     entry               

  Multiple projects  Yes (current        Multiple --- current design
  per user           design) vs Single   supports it; row-level security
                     active project per  handles visibility
                     user                

  Regeneration       User types feedback Optional text field: if user
  feedback           vs just clicks      enters feedback, inject it into
                     Regenerate          next agent call as correction
                                         context
  ------------------ ------------------- ---------------------------------

**13. Glossary**

  --------------------- -------------------------------------------------
  **Term**              **Definition**

  Agent                 A Copilot Studio AI assistant with a specific
                        system prompt and defined scope of work

  APL                   Agentic Project Launcher --- the name of this
                        system

  Canvas App            A Power Apps application built by dragging and
                        dropping controls; runs in browser or mobile

  Copilot Studio        Microsoft\'s platform for building custom AI
                        agents and chatbots

  Dataverse             Microsoft\'s cloud-based relational data store,
                        native to the Power Platform

  Definition of Done    A shared standard that defines when a user story
  (DoD)                 or sprint is truly complete

  Given/When/Then       Behavioral acceptance criteria format: Given
                        \[precondition\], When \[action\], Then
                        \[outcome\]

  Power Automate        Microsoft\'s workflow automation tool; the
                        orchestration layer in this system

  RACI                  Responsible, Accountable, Consulted, Informed ---
                        a matrix clarifying team roles per task

  Sequential Handoff    The design principle in this system where no
                        agent starts until the previous agent is approved

  Story Points          An estimate of effort (not time) using the
                        Fibonacci sequence; assigned to user stories

  System Prompt         The hidden instruction set given to an agent that
                        defines its persona, rules, and output format

  UAT                   User Acceptance Testing --- validation that the
                        delivered software meets business requirements
  --------------------- -------------------------------------------------

*--- End of Document ---*
