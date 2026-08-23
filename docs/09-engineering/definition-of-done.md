# LifeOS — Definition of Done (DoD)

To maintain enterprise engineering quality and reliable delivery, a feature or task is considered **Done** only when all items on this checklist are satisfied.

---

## The 16-Point Definition of Done Checklist

1. [ ] **Requirement Defined**: The feature is tied to a documented Functional Requirement (`FR-xxx`) and User Story (`US-xxx`).
2. [ ] **Acceptance Criteria Defined**: Formal Given-When-Then scenarios are documented and verified.
3. [ ] **Technical Design Reviewed**: The implementation aligns with documented architecture and relevant ADRs.
4. [ ] **Code Implemented**: Clean, readable, idiomatic code adhering to frontend and backend coding standards.
5. [ ] **Unit Tests Added**: New business logic, models, and utility functions are covered by unit tests.
6. [ ] **Integration Tests Where Appropriate**: API endpoints and database queries are verified against test instances.
7. [ ] **Error Handling Implemented**: Edge cases, invalid inputs, and external failures return appropriate HTTP status codes and structured error messages.
8. [ ] **Logging Implemented**: Important events and lifecycle milestones log structured JSON with context.
9. [ ] **Security Considerations Reviewed**: User data isolation verified (`user_id` filtering), inputs sanitized, no SQL/NoSQL injection vectors.
10. [ ] **Documentation Updated**: Relevant documentation (API specs, architecture diagrams, READMEs) updated to reflect changes.
11. [ ] **Pull Request Created**: PR opened with standard template, clear summary, and linked issue number.
12. [ ] **CI Passes**: Automated linting, typechecking, and test suite execution pass with zero errors.
13. [ ] **Code Reviewed**: At least one peer engineer has reviewed and approved the pull request.
14. [ ] **Merged**: The pull request is squashed/rebased and merged into the protected `main` branch.
15. [ ] **Deployment Completed**: Automated deployment builds and runs successfully in the target environment (where applicable).
16. [ ] **Smoke Test Completed**: Manual or automated smoke test confirms the feature operates correctly in the deployed runtime.
