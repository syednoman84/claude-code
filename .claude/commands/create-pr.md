Create a GitHub Pull Request for the current branch using the pr-agent.

Before invoking the pr-agent, check if the user is on the `main` branch:

```bash
git branch --show-current 2>&1
```

If the current branch is `main` or `master`, stop and tell the user:

```
You are on the main branch. Create a feature branch first:

  git checkout -b feature/products-crud-api

Then re-run /create-pr.
```

If the branch is already a feature branch, invoke the pr-agent now with the following context:

- Project: Products CRUD API
- Base branch: main
- The agent should: check gh auth, analyse the diff vs main, stage and commit any uncommitted changes, push the branch, draft the PR title and body, and run `gh pr create`.
- The quality gate (mvn clean install) must pass before the PR is created.

Present the pr-agent's full output including the PR URL to the user.
