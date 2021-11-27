## Introduction
This Project tries its best to adhere to GitFlow best practises. You can find the conventions we follow, and the rules we enforce (via tools like [Husky](https://github.com/typicode/husky)) below.

[General GitHub Workflow](https://guides.github.com/introduction/flow/)

## [CommitLint](https://github.com/conventional-changelog/commitlint)

In order to keep commit messages clean and meaningful, we use commitlint to set up restriction for commit messages

In general the pattern mostly looks like this:

`type(scope?): subject  #scope is optional`

Real world examples can look like this:

- `chore: run tests on travis ci`

- `fix(server): send cors headers`

- `feat(blog): add comment section`

Common types according to commitlint-config-conventional (based on the the Angular convention) can be:

```
build
ci
chore
docs
feat
fix
perf
refactor
revert
style
test
```
If you're having trouble understanding what to use when refer to [this cheatsheet](https://cheatography.com/albelop/cheat-sheets/conventional-commits/)

## Git Branch Naming Convention

Branch name should be in kebab case. branches should always start with the issue number they are related to, followed by a succinct description of the issue being solved. For example if an issue with ID 10 is open that has the title "Unable to upload multiple images", then the branch name might be: 
`10-image-upload` or `10-multi-image-bug`