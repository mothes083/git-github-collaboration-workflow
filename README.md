# Git and GitHub Collaboration Workflow

## Project Overview

This project demonstrates a practical Git and GitHub collaboration workflow, including feature branches, Pull Requests, branch protection, and merge conflict resolution.

## Objectives

- Understand Git version control.
- Create and manage feature branches.
- Push changes to GitHub.
- Create and merge Pull Requests.
- Protect the main branch.
- Intentionally create and resolve a merge conflict.
- Document the development workflow.

## Tools Used

- Git
- GitHub
- Git Bash
- Windows 10

## Branches and Pull Requests

### Pull Request #1
Branch: `feature/add-project-overview`

Added `project-overview.md` describing the project objectives, tools, and workflow.

### Pull Request #2
Branch: `feature/add-conflict-demo`

Added `conflict-demo.txt` with the initial project status.

### Pull Request #3
Branch: `feature/resolve-merge-conflict`

Created a different version of `conflict-demo.txt` and resolved the intentional merge conflict.

## Merge Conflict Demonstration

An intentional add/add merge conflict was created because two feature branches independently added a file with the same name but different content.

The conflict was detected when the latest `main` branch was merged into `feature/resolve-merge-conflict`.

Git displayed conflict markers:

- `<<<<<<< HEAD`
- `=======`
- `>>>>>>> origin/main`

## Conflict Resolution

The conflict was resolved manually by replacing the conflicting content and removing all conflict markers.

The final content of `conflict-demo.txt` is:

Project status: merge conflict successfully resolved by combining changes from feature branches 2 and 3.

The resolved file was staged and committed successfully.

## Git Workflow

1. Create a feature branch.
2. Make changes to project files.
3. Stage changes using `git add`.
4. Commit changes using `git commit`.
5. Push the branch to GitHub.
6. Create a Pull Request.
7. Review and merge the Pull Request.
8. Fetch and merge updates from the main branch.
9. Resolve conflicts when required.

## Conclusion

This project demonstrates the essential Git and GitHub collaboration practices used in software development, including branch management, Pull Requests, branch protection, and merge conflict resolution.
