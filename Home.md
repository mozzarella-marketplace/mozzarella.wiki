# Mozzarella PRD

## 1. Product Overview & Core Vision

**Mozzarella** is an interactive learning platform that teaches high school students how to solve real-world problems by working with simulated, AI-powered clients.

Instead of receiving traditional static exercise descriptions, students discover requirements through conversation, formulate a structured **User Story**, write their implementation locally in their preferred IDE, and submit source code for logical verification.

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│ 1. Discover     │ ──> │ 2. Define       │ ──> │ 3. Implement    │
│ Talk to Client  │     │ Write User Story│     │ Work in IDE     │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
┌─────────────────┐     ┌─────────────────┐              │
│ 5. Complete     │ <── │ 4. Evaluate     │ <────────────┘
│ Earn Coins      │     │ AI Logic Review │ (Iterate on Fail)
└─────────────────┘     └─────────────────┘

```

### Core Pedagogical Principles

1. **Student Controls the Pace:** The student decides when they have enough information to stop chatting and start coding. The AI client does not gate progress or force a minimum chat length.
2. **Explicit Requirements Formulation:** Drafting a User Story inside Mozzarella is a mandatory step, making specification synthesis an explicit learning outcome.
3. **Logic Over Formatting:** Submissions are evaluated strictly for functional correctness against hidden client requirements—syntax, style, and formatting are not evaluated in the MVP.

---

## 2. Scope & Boundaries

| Category | In Scope for MVP | Out of Scope for MVP |
| --- | --- | --- |
| **Authentication** | Class Code + Student ID login | Ministry of Education SSO, OAuth, password resets |
| **Catalog** | 5 fixed, predefined client scenarios | Dynamic AI scenario generation, user marketplace |
| **Discovery** | Conversational AI client persona | Teacher intervention in active chat |
| **Languages** | **Language Agnostic** (Inputs accepted in any language; prompts calibrated for Java/C#) | Language-specific compilers or static linters |
| **Execution** | Paste code from local IDE | In-browser code runner, sandbox, execution runtime |
| **Evaluation** | AI logical compliance evaluation | Automated test suites, unit testing, formatting checks |
| **Analytics** | Individual student session persistence | Teacher analytics dashboard, class reports |
| **Rewards** | Single-time coin grant per completion | Virtual shop, avatars, or complex economy |

---

## 3. Student User Flow

```
[Screen 1: Login]
  │
  ▼
[Screen 2: Marketplace] ──► Select 1 of 5 Client Assignments
  │
  ▼
[Screen 3: Client Conversation] ──► Uncover requirements via natural chat
  │
  ▼
[Screen 4: User Story Input] ──► Write solution specification (Required)
  │
  ▼
[Screen 5: Code Submission] ──► Paste code written in local IDE
  │
  ▼
[Screen 6: Feedback & Iteration]
  ├── Approved ──► [Screen 7: Completion & Coins]
  └── Rejection ─► Review in-character feedback, revise code, & resubmit

```

---

## 4. Functional Requirements

### FR-01: Authentication & Access Control

* **Description:** Simple credential entry using a class code and personal student ID.
* **Acceptance Criteria:** Valid credentials restore existing student progress; invalid credentials block entry and render an error message.

### FR-02: Client Marketplace

* **Description:** A catalog displaying 5 predefined client cards with active status indicators (`Not Started`, `In Progress`, `Completed`).
* **Acceptance Criteria:** Opening an assignment loads the student's isolated state without blending data across clients.

### FR-03: Client Discovery Chat

* **Description:** An in-character AI chat simulation representing the client's problem statement.
* **Acceptance Criteria:** The AI responds naturally without revealing written code solutions or dumping the entire specification at once. Chat history persists across logins.

### FR-04: User Story Specification

* **Description:** A mandatory text entry area where students outline what they intend to build.
* **Acceptance Criteria:** Enforces a minimum length (≥20 characters) before enabling code submission. The story is auto-saved and attached to all subsequent code evaluations.

### FR-05: Code Submission & Logic Evaluation

* **Description:** Input field for pasting source code, which is sent alongside the User Story and hidden client rubric to the AI evaluator.
* **Acceptance Criteria:** Returns an explicit `Approved` or `Needs Work` result accompanied by in-character feedback focusing on missing functional requirements.

### FR-06: Rewards & State Completion

* **Description:** Completion tracking and coin allocation upon satisfying requirements.
* **Acceptance Criteria:** Coins are awarded **exactly once** per client scenario upon first approval. Re-submissions on completed scenarios do not grant additional coins.

### FR-07: Progress Persistence & Data Isolation

* **Description:** Session and state retention across application reloads or logins.
* **Acceptance Criteria:** Refreshing or re-logging restores the exact chat history, last drafted story, latest code version, and current coin balance. Student data is completely isolated.

---

## 5. Programming Language Policy

* **Platform Design:** **Language Agnostic.** The platform receives raw text input and does not restrict submissions based on file extensions or syntax.
* **Target Curricula:** Prompt calibration and client requirements are primary-tuned for **Java** and **C#** introductory patterns (arrays, conditionals, basic loops, methods).
* **Evaluation Focus:** The evaluator assesses algorithm logic rather than language-specific boilerplate or syntax quirks.

---

## 6. Open Product Decisions

* **Account Provisioning (P1):** Pre-seeded batch generation of class and student IDs delivered via CSV to pilot instructors.
* **Replayability (P2):** Completed scenarios remain accessible for students to test alternative implementations, but coin rewards remain locked after initial completion.
* **User Story Editing (P2):** Students may update and edit their User Story at any point during code iteration.