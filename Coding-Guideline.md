This document is a coding guideline for the KU-Vein project to ensure consistency and maintainability.

## Naming Convention
### Branch naming
```md
Kebab case: newly-create-branch
```

### For Python
```md
Files name: Snake case `file_name.py`
Local variable and functions: Snake case `var_name` / `function_name`
Global variable: Uppercase `VARNAME`
Class name: Pascal case `VarName`
```

### For Javascript
```md
Files name: Lowercase `filename.js`
Local variable: Camel case `varName`
Global variable: Uppercase `VARNAME`
Class name and functions: Pascal case `VarName` / `FunctionName`
```

## Using if else
Uses if else for JavaScript only in this format
```Javascript
if (condition) 
{
  // codes
}
else 
{
  // codes
}
```

## Commit messages
- feat: Commits, which adds a new feature
- fix: Commits, that fixes a bug
- refactor: Commits, that rewrite/restructure your code, however, do not change any behavior
- perf: Commits are special refactor commits, that improve performance
- style: Commits, that do not affect the meaning (white space, formatting, missing semi-colons, etc)
- test: Commits, that add missing tests or correct existing tests
- docs: Commits, that affect documentation only
- build: Commits, that affect build components like build tool, ci pipeline, dependencies, project version, ...
- ops: Commits, that affect operational components like infrastructure, deployment, backup, recovery...
- chore: Miscellaneous commits e.g. modifying .gitignore
- When merging the branch use a commit message that explains the process such as
  - ```Merge 'branch_name' branch into main```
  - ```Merge branch_name into main```

[commit message style reference](https://medium.com/front-end-weekly/how-to-write-good-git-commit-messages-like-a-pro-2c12f01569d9)

## Indentation
Backend
- Uses 4 spaces for indentation.

Frontend
- Uses 2 spaces for indentation.