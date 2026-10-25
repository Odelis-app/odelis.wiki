# Development Guide

## 1. Purpose

This guide describes the development practices used to maintain and improve Odelis.

The goal is to keep changes understandable, testable, and consistent with the project's direction.

## 2. Development Principles

Development should follow a few core principles:

- **Incremental changes** — Prefer focused improvements over large, unrelated changes.
- **Preservation** — Avoid breaking existing features or losing user data.
- **Verification** — Test changes before considering them complete.
- **Reviewability** — Keep changes clear enough for meaningful code review.
- **Documentation** — Document important behavior and technical decisions.
- **Consistency** — Follow the existing architecture and design system unless there is a deliberate reason to change them.

## 3. GitHub Workflow

Odelis uses GitHub to manage its source code and development history.

A typical feature workflow is:

1. Identify a problem or improvement.
2. Create a dedicated branch for the change.
3. Make the smallest practical set of related edits.
4. Test the affected functionality.
5. Commit the changes with a descriptive message.
6. Open a pull request against the main branch.
7. Review the changes and resolve any issues.
8. Confirm required checks pass.
9. Merge when the change is ready.

The exact workflow may vary for documentation-only changes or small maintenance tasks.

## 4. Branches

Branches allow changes to be developed independently from the main branch.

Use descriptive names that communicate the purpose of the work.

Examples:

- `feature/task-categories`
- `fix/planner-layout`
- `docs/update-development-guide`

Avoid combining unrelated features and fixes in one branch.

## 5. Commit Messages

Commit messages should briefly describe the change.

Examples:

- `feat: add task category filters`
- `fix: preserve categories after refresh`
- `docs: update development guide`
- `refactor: simplify task rendering`

These prefixes are suggested conventions. Use the repository's established conventions where they differ.

## 6. Pull Requests

Each pull request should explain what changed and why.

A useful pull request description includes:

- **Summary** — What was changed?
- **Reason** — What problem does it solve?
- **Testing** — What was tested, and what were the results?
- **Notes** — Any limitations, follow-up work, or behavior that deserves attention.

Keep pull requests focused so reviewers can understand the change without having to reconstruct its purpose.

## 7. Testing

Testing should cover both the new behavior and relevant existing functionality.

For changes involving tasks, categories, notes, or schedules, consider checking:

- The feature works under normal conditions.
- Inputs and edge cases behave sensibly.
- Filters and navigation remain functional.
- Changes persist after refreshing the page where applicable.
- Existing data remains intact.
- Empty states and error conditions are handled appropriately.
- The interface remains usable at different screen sizes when layout changes are involved.

Record what was actually tested. Do not describe a test as passing unless it was performed and passed.

## 8. Data Safety

Odelis currently relies on browser local storage for supported application data.

Changes to storage keys, data formats, migrations, imports, or exports require particular care.

Before changing data handling:

- Identify the existing data format.
- Consider how existing users' data will be preserved.
- Test migration and compatibility behavior where applicable.
- Avoid clearing or replacing stored information unexpectedly.
- Verify import and export behavior when affected.

## 9. Code Review and Repository Rules

Pull requests should follow the repository's branch protection rules and required checks.

Review should focus on correctness, regressions, maintainability, data safety, and consistency with the project's goals.

Required approvals must come from an eligible reviewer under the repository's configured rules. Passing automated checks does not necessarily replace a required review.

## 10. Documentation

Update documentation when a change affects important user-facing behavior, architecture, development procedures, or design conventions.

Documentation should describe the current implementation accurately. Planned features should be identified as plans rather than existing functionality.

## 11. Definition of Done

A change is ready to merge when:

- Its purpose is clear.
- The implementation is complete for the intended scope.
- Relevant tests have been performed.
- Known regressions and issues have been addressed or documented.
- Required reviews and checks are satisfied.
- Related documentation has been updated when necessary.

## Related Pages

- [[Home](https://chatgpt.com/g/g-p-6ad29419a4e881919fd676067562832b-odelis/c/Home)](Home)
- [[Project Overview](https://chatgpt.com/g/g-p-6ad29419a4e881919fd676067562832b-odelis/c/Project-Overview)](Project-Overview)
- [[Architecture](https://chatgpt.com/g/g-p-6ad29419a4e881919fd676067562832b-odelis/c/Architecture)](Architecture)
- [[Design System](https://chatgpt.com/g/g-p-6ad29419a4e881919fd676067562832b-odelis/c/Design-System)](Design-System)
- [[Roadmap](https://chatgpt.com/g/g-p-6ad29419a4e881919fd676067562832b-odelis/c/Roadmap)](Roadmap)

---

*Odelis — A space for thought.*