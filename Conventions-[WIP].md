# Sprint Lifecycle (Weekly) [PROPOSED]
1. `Fri`: Meeting - Pick up tickets, propose a solution
1. `Sat-Tues`: Code
1. `Tues/Weds`: Standup
1. `Weds-Fri`: Code
    1. `Thurs`: Review (by midnight)
1. `Fri`: Next sprint

# Definition of 'Done' [PROPOSED]
An issue and/or feature is deemed complete when...
- Solution proposed and approved by team member
- Mobile and tablet-responsive solution added
- PR raised and approved by lead + another required reviewer
- Branch merged into main by creator and deployed

# Terminology [PROPOSED]

### Issues/PRs

Our PRs follow the default GitHub template.

**Issue names:** Issues have been identified from the Must-have, Should-have, Could-have, and Would-have features. See [**here**](https://github.com/UoaWDCC/wdcc-website-v3/wiki/Requirements-%5BWIP%5D#requirements) for a list of those issues.

**PR names:** We do not have a stringent convention for PR naming compared to the branch naming, as some pull requests are small in scope and contain sub-features that comprise a larger issue. The expectation amongst the team is that the PR names adequately describe the added functionalities.
**PR contexts:** The contributor opening the PR must describe the PR context in the following format...
- _"Context:"_ High-level description of the PR's purpose (tied to an issue)
- _"What Changed?:"_ Specifying the changes made to implement the whole functionality added.
- _"How To Review:"_ Instructions for other team members to replicate the implemented functionality.
- _"Testing:"_ What testing methods have been applied - unit testing, end-to-end testing or manual user testing?

_**Merging a PR:** We use regular merges with the default merge text, merged by the PR author. The purpose of this was to have a clean blame/authority on changes made to specific areas of the code. This process is set to require two reviewers in addition to the contributor opening the PR._
_![image](https://github.com/UOA-CS732-SE750-Students-2024/project-group-blue-cows/assets/89010303/1f2738d6-090d-4c42-bf67-ead0221b3cff)_

### Branches

**Branch Naming:** Same as issue name `<issueNum>_<issueName>` e.g. `03_user-details`  
Or `_<name>` for branches without an associated issue like bugfixes, e.g. `_deploy-app`

### Commits
The commit message conventions were encouraged to have the following format:
`<gitmoji*> message` e.g. `:sparkles: add sign-in button to sidebar`  

1. ✨ `:sparkles:` new feature
1. 💄 `:lipstick:` UI
1. 🧱 `:bricks:` architecture
1. 🐛 `:bug:` bug fix
1. 🎨 `:art:` code style
1. 🧪 `:test_tube:` tests
1. 🔧 `:wrench:` config
1. 📝 `:memo:` other minor edit

*Conventional terminology (`feat`, `bug`, etc.) was also acceptable to describe commits if preferred by the contributor.