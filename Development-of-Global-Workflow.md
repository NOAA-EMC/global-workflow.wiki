## Code managers

* Kate Friedman - @KateFriedman-NOAA / kate.friedman@noaa.gov
* Walter Kolczynski - @WalterKolczynski-NOAA / walter.kolczynski@noaa.gov
* Dan Iredell - @DanIredell-NOAA / dan.iredell@noaa.gov

## Where to do development?

* In authoritative (main) repository:
  * Work for the upcoming implementation (who: members of global-workflow-developers team)
  * Major new features or port work (who: generally code managers and/or members of global-workflow-developers team)
* In a fork:
  * Everything and everyone else
  * How do I fork this repository? See the following GitHub documentation on forking repos: https://help.github.com/en/github/getting-started-with-github/fork-a-repo

## Protected branches

The following global-workflow branches are protected by the code management team:

* develop (HEAD)
* operations (kept aligned with current production)

These protected branches require the following to accept changes:

1. a pull request with at least 1 reviewer sign-off
2. a code manager to perform the commit

Other authoritative repository branches may also be protected at the request of members of the global-workflow-developers team.

## How to get changes into develop (HEAD) branch

The following steps should be followed in order to make changes to the develop branch of global-workflow. Communication with the code managers throughout the process is encouraged.

1. Issue - Open issue to document changes. Reference this issue in commits to your branches (e.g. git commit -m "Issue #23 - blah changes for what-not code") [Click here to open a new global-workflow issue.](https://github.com/NOAA-EMC/global-workflow/issues/new)
2. GitFlow - Follow [GitFlow](https://nvie.com/posts/a-successful-git-branching-model/) procedures for development (branch names, forking vs branching, etc.). [Read more here about GitFlow at EMC.](https://docs.google.com/document/d/1H5McooP-ZmDIOhcy4zJwdFVk3DyjbJt_Nyqj4QGBRBU/edit?usp=sharing)
3. To fork or not to fork? - If not working within authoritative repository create a fork of the authoritative repository. [Read more here about forking in GitHub.](https://help.github.com/en/github/getting-started-with-github/fork-a-repo)
4. Branch - Create branch in either authoritative repository or fork of authoritative repository. See the "Where to do development?" section for how to determine where. Follow Gitflow conventions when creating branch.
5. Development - Perform and test changes in branch. Document work in issue and mention issue number in commit messages to link your work to the issue ([See "Commit Messages" section below](https://github.com/NOAA-EMC/global-workflow/wiki/Development-of-Global-Workflow#Commit-messages)). Depending on changes the code manager may request or perform additional pre-commit tests.
6. Pull request - When ready to merge changes back to develop branch, the lead developer should initiate a pull request (PR) of your branch (either fork or not) into the develop branch. [Read here about pull requests in GitHub.](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests) Provide some information about the PR in the proper field, add at least one reviewer to the PR and assign the PR to a code manager.
7. Complete - When review and testing is complete the code manager will complete the pull request and subsequent merge/commit.
8. Cleanup - When complete the lead developer should delete the branch and close the issue. "Closing keywords" can be used in the PR to automatically close associated issues.

## Commit messages

_**ALL**_ commits must follow best practices for commit messages: https://chris.beams.io/posts/git-commit/
* Separate subject from body with a blank line
* Limit the subject line to 50 characters
* Capitalize the subject line
* Do not end the subject line with a period
* Use the imperative mood in the subject line
* Wrap the body at 72 characters
* Use the body to explain what and why vs. how

The final line of the commit message should include tags to relevant issues using the following format:
`Refs: #217, #300`


## How to sync fork with the authoritative repository

As development in the main authoritative repository moves forward you will need to sync your fork's branches to stay up-to-date. Below is an example of how to sync your fork's copy of a branch with the authoritative repository copy. The branch name for the example will be "feature/new_thing". [Click here for documentation on syncing forks.](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/syncing-a-fork)

1. Clone your fork and checkout branch that needs syncing:

```
$ git clone https://github.com/JoeSchmo-NOAA/global-workflow.git ./fork
$ cd fork
$ git checkout feature/my_new_thing
```

2. Add upstream info to your clone so it knows where to merge from. The term "upstream" refers to the authoritative repository from which the fork was created.

```
$ git remote add upstream https://github.com/NOAA-EMC/global-workflow.git
```

3. Fetch upstream information into clone:

```
$ git fetch upstream
```

Later on you can update your fork's remote information by doing the following command:

```
$ git remote update
```

4. Merge upstream feature/other_new_thing into your branch:

```
$ git merge upstream/feature/other_new_thing
```

5. Resolve any conflicts and perform any needed "add"s or "commit"s for conflict resolution. 

6. Push the merged copy back up to your fork (origin):

```
$ git push origin feature/my_new_thing
```

6. Note the sync in the GitHub issue tracking your work.

Done!

Moving forward you'll want to perform the "remote update" command regularly to update the metadata for the remote/upstream repository in your fork (e.g. pull in metadata for branches made in auth repo after you forked it):

```
$ git remote update
```