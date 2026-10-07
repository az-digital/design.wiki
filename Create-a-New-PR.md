Every PR needs to be associated with an issue. First, [make an issue](https://github.com/az-digital/design/wiki/Create-a-New-Issue), then link a branch, then link a PR.

## Make a branch

After you created an issue, you need to create a branch off of the main repository if modifying the main design system.

1. Click on "Create a branch" in the right column of an issue under Development
2. Ensure the branch name has the issue number and description
3. Ensure the destination is `az-digital/design` and branch source is `main`
4. Click on the "Create branch" button

### Work on the issue in GitHub

One way you can make code changes is to modify the files directly in GitHub.

1. Click on the created branch from the issue page
   - The URL should look like this: https://github.com/az-digital/design/tree/[branch-name]
2. Navigate to the desired file you want to edit
3. Click on the pencil icon in the top right to edit the file
4. Make the desired changes
5. Click "Commit changes..." in the top right
6. Add a commit message
7. Ensure you are committing to your branch
8. Click "Commit changes"

#### Helpful tips

- Design system pages live in `packages` > `storybook` > `stories` > `Primary` > etc..
- You can use [Markdown live preview](https://markdownlivepreview.com/) to see your changes in real time

## Make a PR (pull request)

Making a Pull Request means you are asking the community to review and approve your changes to the main repository which is referenced by all.

1. Navigate to the [Pull requests](https://github.com/az-digital/design/pulls) tab
2. Click the "New pull request" button
3. Keep `base: main` as-is
4. Change the `compare: main` dropdown to your branch name
5. Click "Create pull request" button
6. Add a title and description
7. Assign yourself to the newly created PR
8. Complete the other fields in the right column
9. Click "Draft pull request" or "Create pull request" button below the description

### Helpful tips

- In the title, add closing keywords associated with your issue such as "Closes #55: PR title".
- In the description, add closing keywords to automatically link the PR with the issue such as "Closes #55".
- In the description, add testing instructions to help reviewers.
