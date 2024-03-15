# List of known bugs based on type and date
## 20240315
### ESLINT/HUSKY/LINT-STAGED
- Discovered by @MikiV in VSCode

- Documented by @ViktorI

Changing folder names on existing folders causes issues during commits

Note:

- Getting this error **doesn't require you to push any code**, as it prevents you from applying your changes to the repo.

- If you are able to push this code, you are doing something illegal or something wrong.

Steps to Replicate: 
1. Initial Commit

Create a component with a generic folder structure.

`components/reusable-components/Button`
`components/reusable-components/Button/Button.tsx`
`components/reusable-components/Button/button.modules.scss`
```
git add .
git commit -m "init commit"
```
2. Broken Commit

Change the components names to **lowercase**.

`components/reusable-components/button`
`components/reusable-components/button/button.tsx`
`components/reusable-components/button/button.modules.scss`

```
git add .
git commit -m "broken commit"
```

Theory:

`lint-staged` checks for the repository version of the file and `eslint --fix` forces the names to match.
It does not ignore casing.

Confirmed fix:
1. Delete the component locally and push the change to the repo. Then create a new component with the desired casing.

Possible fix:
1. force a push on the repo, bypassing commit validation `git commit --no-verify -m "Commit message"`
- it doesn't solve the underlying problem (folder casing) and should be avoided.

Test on: 
- VSCode
- IntelliJ
- cmd
- powershell
- git bash

Test case:
- check `components/reusable-components/BuTtOn/BuTtOn` (random capitalization) makes the same issue.