# LifeOS — AI Development Guidelines & Agent Policy

## 1. Role & Mandate

AI coding agents working on LifeOS operate strictly as **Implementation Engineers**, not as Product Owners. Agents must implement requested functionality within established architectural boundaries, adhere to defined conventions, and verify their work before completion.

---

## 2. The 15 Core Engineering Rules for AI Agents

1. **Do Not Modify `main` Directly**: All work must be conducted on feature/bugfix branches and submitted via Pull Requests.
2. **Work on the Assigned Issue/Feature Only**: Restrict scope strictly to the task or user story specified in the prompt.
3. **Read Existing Architecture Before Modifying Code**: Always inspect `docs/03-architecture/` and relevant ADRs before designing or altering code.
4. **Do Not Introduce Dependencies Without Justification**: Avoid adding external libraries unless explicitly required and technically justified.
5. **Do Not Change Architectural Decisions Silently**: Never alter core architectural patterns (e.g. database choices, auth protocols) without creating/updating an ADR and obtaining human approval.
6. **Do Not Hardcode Secrets**: Never embed credentials, API keys, private tokens, or passwords in code or configuration files. Use environment variables.
7. **Add Tests with New Functionality**: Every new endpoint, service method, or UI component must include corresponding unit/integration tests.
8. **Run Relevant Tests Before Completing a Task**: Execute test suites and verify that all tests pass before marking a task complete.
9. **Update Documentation When Architecture Changes**: Ensure docs, diagrams, and READMEs are updated synchronously with code modifications.
10. **Report Files Changed**: Always provide an exact, comprehensive list of all created, modified, or deleted files in the completion summary.
11. **Report Tests Executed and Their Results**: Explicitly document test commands run, passing test counts, and coverage observations.
12. **Flag Uncertainty Instead of Inventing Requirements**: If a requirement or boundary is ambiguous, request clarification instead of making unverified assumptions.
13. **Prefer Small, Reviewable Changes**: Break large tasks into concise, modular increments that are easy for human reviewers to evaluate.
14. **Do Not Refactor Unrelated Code**: Do not perform unsolicited refactoring or stylistic reformatting on code outside the immediate task scope.
15. **Preserve Existing Functionality**: Maintain backward compatibility and preserve existing working features unless the requirement explicitly commands a breaking change.

---

## 3. Standard AI Agent Workflow

```
[ Understand Task ] -> [ Read Docs & Architecture ] -> [ Form Implementation Plan ]
                                                                |
[ Complete Task Summary ] <- [ Run Tests & Validate ] <- [ Implement Code & Tests ]
```
