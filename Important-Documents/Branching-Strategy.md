## Branching strategy
The `master` branch contains stable versions of the project. It can be merged to only from the `devel` branch.
  
`devel` is the development/staging branch; it is protected in the same way as `master`. When working on a fix / new feature, a developer:
- Creates a new branch off `devel` (say, `featurebranch`)
- Commits to it as appropriate
- When the `featurebranch` tests are complete, the developer creates a merge request from `featurebranch` into `devel` (marking the feature branch for deletion after merge)
- If the build/test pipeline succeed, and after the changes have been reviewed by at least one other developer, the merge request can be accepted

`devel` is periodically merged into `master` in the same way feature branches are merged into `devel`, but at a slower rate (likely once per iteration / version of the project). 

Continuous integration pipelines only run on changes to `master` or `devel`.