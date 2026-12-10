
feature/approval-plugin

Backend

This is an initial review of the backend. I did not check the code in detail. The approval backend lives in one file, src/resolvers/resolver.js, which is large. It holds roughly 40 endpoints, every storage key, the approval email HTML, audit hashing, and the business rules. That layout causes the problems below.

1. Missing JSDoc in all resolver functions

2. We need to break the monolith into a layered architecture so the code is easier to maintain, read, and reuse.

3. Authorization must apply consistently to all methods. The category and group endpoints check for Jira administrator permission. saveApprovalWorkflow, updateApprovalWorkflow, toggleApprovalWorkflow, and deleteApprovalWorkflow do not check it.

Layered architecture

Layers, from top to bottom:
1. Resolvers (resolvers/*.js): thin wiring. Reads the payload, declares the access level, and calls one service.
2. Services (services/*.js): approval flows, workflow config, and Jira transitions. This is the only layer that decides what a change does.
3. Validation (validation/*.js) and templates (templates/*.js): pure functions with no I/O.
4. Repositories (repositories/*.js): the only code that calls kvs.get and kvs.set.
5. Forge KVS and Jira REST / notify API (external).

Rule: each layer imports only from the layers below it. No layer imports a resolver.

Current state: 23 endpoints in resolvers, 12 service files, 4 validation files, 1 template file, and 8 repository files.

Known exceptions:
- getProjectIssueTypes and UsersAndRolesData call Jira directly from the resolver.
- getApprovalWorkflows and getIssueApprovalCategories read repositories directly, skipping services.
- getApprovalPanelData writes to storage during a read.

Open decisions:
- Decide whether groups are required when e-signature is off.
- Choose a transition recovery approach.
- Decide between kvs.transact() and per-issue keys for the search index.

Note: I have uploaded a restructured sample. It contains real refactored code, but an agent generated it, so it needs review before use. It is mostly for learning.
