This project is done by the [NIAEFEUP](https://ni.fe.up.pt/) student branch at FEUP. If you're a member of NIAEFEUP, please read this guide carefully and reach out to the current project manager. We have a list of [issues](https://github.com/NIAEFEUP/website-niaefeup-backend/issues) but usually have priorities aligned with the team. Otherwise, if you still want to contribute to the website, you can always help by forking the repository and opening a pull request that solves a given issue.

## Contents

- <a href="#steps-to-contribute">Steps to Contribute</a>
- <a href="#common-git-commands">Common Git Commands</a>

## Steps to Contribute

- Check our list of [issues](https://github.com/NIAEFEUP/website-niaefeup-backend/issues) and choose one that you find interesting.
- Contact the project manager to inform them of your choice (optionally, you can ask them for issue suggestions).
- Create a new branch from `develop`. We follow a [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) approach and our naming follows the pattern `feature/<new-feature>`, `fix/<bug-explanation>` and so on.
- We don't have a convention for commit messages but please make your commit history readable and concise.
- When you have some work done, push your branch and open a Pull Request as a [Draft](https://github.blog/2019-02-14-introducing-draft-pull-requests/). When you're finished, mark it as `Ready for Review`.
- Don't forget to write tests and documentation (API or wiki) for your new feature!
- Ask some of your peers for a code review. We currently have a minimum of 2 approvals in order to merge a PR. This is very important to maintain a quality code base and to learn about new additions.
- If necessary, update your branching by rebasing/merging from `develop`.
- Congratulations, you can now merge your changes! 🚀 

## Common Git Commands

```
git switch -c feature/new-cool-thing

git add -A
git commit -m "Added this really cool thing"

git push -u origin feature/new-cool-thing

git rebase develop // update your branch
git rebase -i HEAD~5 // change your last 5 commits (rewrite history)
git commit --amend // change the last commit
git push --force-with-lease // push after rebasing or amending a commit (be careful)
```