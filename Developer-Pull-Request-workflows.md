## General PR Info
* For development PRs (which are 99% of all PRs), the team works off the `dev` branch.
* When starting on a new task/issue, base your branch off `dev` to start. 
    * when possible, name the branch with your initials and the GitHub issue number you plan to tackle. For example, to tackle issue 199, Aaron Clark would create a branch called `ac-199`.
    * It’s less preferred for you to fork the repo and submit a PR from a branch on your personal GitHub.
* FYI - when we're ready to release a new version of the package, we'll merge `dev` into `master` and increment the version number to a new minor/major release.
* On your PR that closes out the 2nd open issue that you've closed, add your info to the `DESCRIPTION` file with role [ctb] which stands for "contributor". You can update your role to [aut] which stands for "author" when you've completed at least two of the following achievements:
  * Closed 6 open issues with PR's
  * its been at least 6 months since your first commit & faithfully attend bi-weekly dev meetups
  * have committed 1,000 lines of code
* For a PR to be eligible for merge, you must have:
    * At least 1 review approval
    * All conversations resolved
    * All GitHub actions workflows passing

## PR checklist:
* Submit PR's to `dev` branch.
* If the PR’s is a work-in-progress, please convert it to “draft” until ready for review.
* Did I Increment the dev version using `usethis::use_version("dev")` and update the NEWS.md file with a bullet point or two describing the changes, linking to the GitHub issue when possible?
* In the PR body, did I describe the problem or at least reference it using #? This info should be in NEWS.md as well.
* Did I describe the solution? This could be in NEWS.md as well, if you think the users need to know.
* Did my solution include a new function? Did I write a unit test for that function? That's required!
* Did my PR solve a known bug? Did you write a unit test to test that your solution solves the bug? That's required!
* Is there an opportunity to show a screenshot of the problem & solution? If so, please include it. It helps everyone’s comprehension of the problem and shows what you are observing first hand.
* Did my PR result in changes to the database schema? Did I run `creating_testing_databases.R` in the `data-raw` folder? If not, please do. It keeps the testing databases current with the code base.
* Did I run `run_dev.R` recently, to update any & all `.Rd` files?
* Are there any failed GitHub Actions workflows. If so, please resolve!
* Are there any merge conflicts? Please resolve!
* If and only if all the above are complete... did I assign the appropriate reviewer(s) to the PR?
    * This dev team leverages a "[PR review schedule](https://github.com/pharmaR/riskassessment/wiki/Developer-PR-Review-Scheduling)" where we rotate through pairs of developers to review each two week sprint cycle. Please read the linked wiki as it contains lots of logistical guidelines.