# PR branch freshness

The reusable workflow checks that a pull request's source branch contains the current target branch. It fails when the source branch is behind and reports the target that must be merged in.

On GitHub Free private repositories, this is a visible check only. It cannot prevent merging. Native ruleset enforcement is tracked separately in [#9](https://github.com/8fold/.github/issues/9).

## Install in another repository

Use the organization workflow template:

1. Open the target repository on GitHub.
2. Select **Actions**, then **New workflow**.
3. Under the organization's templates, select **PR branch freshness**.
4. Review the generated caller workflow and commit it to a new branch.
5. Open a pull request. The freshness check should run on that PR.

The template installs `.github/workflows/pr-branch-freshness.yml` in the target repository. Its only job calls the canonical reusable workflow in this repository; the ancestry logic is not duplicated.

If the template is unavailable, copy [the caller template](https://github.com/8fold/.github/blob/main/workflow-templates/pr-branch-freshness.yml) into that location through a pull request.

## Update a stale pull request

Use GitHub's **Update branch** action, or merge the current target into the source branch and push the merge commit:

```sh
git fetch origin
git merge origin/main
git push
```

Replace `main` when the pull request targets another branch. Do not rewrite pushed history.

## Updates and limitations

The caller references the reusable workflow at `@main`, so improvements to the central workflow reach adopters without editing each caller. Changes to the caller's triggers or permissions still require an explicit repository change.

Fetching the target branch in a private repository uses the caller's existing `github.token` through GitHub CLI's credential helper. The workflow requires only `contents: read`; no additional secret or long-lived credential is needed.

The check is intentionally separate from the existing issue-template and documentation sync workflows. Those workflows commit directly to every active repository, which bypasses per-repository review and can create independent histories in split mirrors (8fold/efqs-mono#295). Workflow files also require distinct write permission.

If automated distribution becomes necessary, use an allowlist and open pull requests in the selected repositories. Do not add workflow writes to the direct-commit sync jobs.
