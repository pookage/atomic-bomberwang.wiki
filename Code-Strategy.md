## Broad Guidelines

- `master` should, at all times, be as stable as possible and containing only functional features
- `dev` is the stable in-development branch to be branched from whenever a new feature is being worked on.
- each issue being worked on should have its own branch

## Branching / Merging

Whenever a new feature is being worked-on:

1. Switch to `dev` with `git checkout dev`
2. Ensure that your local `dev` is up-to-date with `git pull`
3. Create your new feature branch based on the issue details with `git checkout -b [milestone]/[issueNo]/[issue-slug]`
4. When the feature is complete, open a new Pull Request and set the `base` to `dev`

## Pull Requests

1. Make sure the `base` is `develop` and not `master`
2. Assign @pookage as the Reviewer
3. Assign the PR to both @pookage and yourself
4. Apply whichever labels applied to the original issue
5. Apply the same Project and Milestone as the original issue
6. At the start of the comment add `Closes #[issuseNo]`
7. Summarise the feature(s) being added