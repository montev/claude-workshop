# Workshop: Using Claude for Project Bootstrap

## Goal
Establish a reusable foundation of governance documents that serve as the
authoritative basis for every new project. These documents guide Claude's
behavior, enforce coding standards, define architecture, and ensure security.

---

## Foundation Documents (System-Wide)

| File               | Purpose                                                                 |
|--------------------|-------------------------------------------------------------------------|
| ARCHITECTURE.md    | Defines tech stack, design patterns, system boundaries, and ADRs        |
| CLAUDE.md          | Coding standards, style guide, and behavioral rules for Claude          |
| REQUIREMENTS.md    | Authoritative functional and non-functional requirements                 |
| SECURITY.md        | Security controls derived from CIS/PCI-DSS, tied to architecture choices|

---

## Step-by-Step Workflow

### Phase 1 — Project Setup (Foundation Documents)

**Step 1 — Create ARCHITECTURE.md**
Prompt: "I am starting a new project for <project>. Please create an
ARCHITECTURE.md file."
→ Defines tech stack, infrastructure, patterns, and key decisions.
   All later documents reference this.

**Step 2 — Interview Claude to create CLAUDE.md (coding standards)**
Prompt: "Please interview me about coding standards and style for CLAUDE.md.
Skip security for now — I will handle that separately."
→ Claude asks targeted questions about language, formatting, test strategy,
   naming conventions, etc. This file governs how Claude writes code.

**Step 3 — Create REQUIREMENTS.md**
Prompt: "Please help me create a REQUIREMENTS.md based on @ARCHITECTURE.md
and our discussion."
→ Defines features, constraints, and acceptance criteria. This is the
   authoritative source of truth for what to build.

**Step 4 — Create SECURITY.md**
Prompt: "You now have @ARCHITECTURE.md, @CLAUDE.md, and @REQUIREMENTS.md.
Please build SECURITY.md based on best security practices aligned to CIS
and PCI-DSS standards, informed by the choices made in those files."
→ Security controls are derived AFTER architecture and requirements are
   known, so controls are relevant and not generic.

---

### Phase 2 — Development Workflow (Feature Issues)

**Step 5 — Add unit test framework requirement to CLAUDE.md**
Prompt: "Update CLAUDE.md to require unit tests for every feature created
(unit-test driven development). Include guidance on the testing framework."
→ Embeds TDD as a non-negotiable standard before any code is written.

**Step 6 — Create first GitHub Issue: Homepage (index page)**
Prompt: "Create a GitHub Issue for building the homepage (index page)."
→ Each page/feature gets its own issue. Include acceptance criteria from
   REQUIREMENTS.md.
→ Create a PR and merge when done.

**Step 7 — Create additional issues (one per page/feature)**
Prompt: "Make a new issue for <feature>. Describe what to build based on
@REQUIREMENTS.md."
→ Repeat for each page or major feature.

---

### Phase 3 — Security Pipeline (CI/CD Integration)

**Step 8 — GitHub Advanced Security issue**
Prompt: "Create a GitHub Issue to enable GitHub Advanced Security (GHAS)
in the CI/CD pipeline."
→ Covers secret scanning, dependency review, and code scanning.
→ Add a note in SECURITY.md referencing GHAS as a pipeline control.

**Step 9 — SAST with Semgrep on every PR**
Prompt: "Create an issue to configure Semgrep as the SAST tool, running on
every pull request."
→ Static analysis catches insecure code patterns before merge.
→ Reference this in SECURITY.md under "Pipeline Controls".

**Step 10 — SCA (3rd-party library scanning) on every PR**
Prompt: "Create an issue to add a Software Composition Analysis (SCA) tool
to scan third-party libraries on every PR."
→ Catches known CVEs in dependencies. Tools: Dependabot, Snyk, OWASP
   Dependency-Check.
→ Reference this in SECURITY.md under "Pipeline Controls".

---

## Ordering Rationale

ARCHITECTURE → CLAUDE.md → REQUIREMENTS → SECURITY → Issues → Pipeline

Each document builds on the previous. Security is intentionally last among
the foundation docs because it should be *derived from* real architecture
choices, not written generically.

---

## Try Out (Hands-On Exercise)

Create a React user profile page with:
- Username and vital user info
- User profile description
- Homepage URL rendered as a clickable HTML link

→ Use this as a test drive of the full workflow: write the issue, let Claude
   code it following CLAUDE.md, verify unit tests are generated, run SAST.
