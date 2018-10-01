# GPSTk Gitlab Project Home

# GPSTk Overview
* GPSTk is a collection of software tools for GNSS intended for use by both SGL and the general public
* GPSTk provides a foundation for other toolkits.
    * Many of the C++ libraries and apps and the python bindings in SGLTk link against GPSTk
    * GPSTk does not and should not depend on anything in SGLTk.
* [Official GPSTk Website](http://www.gpstk.org/bin/view/Documentation/WebHome) for more information

# GPSTk Getting Started
* [How to Decide if your code should be moved into GPSTk](https://github.com/SGL-UT/GPSTk/wiki/Code-entrance-criteria)
* [How to Get Started](https://github.com/SGL-UT/GPSTk/wiki/How-to-Get-Started)

# GPSTk Code Quality
1. [The build system includes automated regression testing](https://github.com/SGL-UT/GPSTk/blob/master/TESTING.md)
1. [Core and External Repos](https://github.com/SGL-UT/GPSTk/wiki/Core-and-Ext-Rules)
1. [GPSTk coding style guidelines](http://www.gpstk.org/bin/view/Development/CodingStandards).

# GPSTk Development Workflow: Essential Guidance
1. Use both git and Github
1. Use feature branches and issue tracking to isolate, track, and communicate
1. Push your feature branches to the central repos so others can see your work, even before merging
1. Pull requests must be used to facilitate quick code reviews, branch integration, and master branch integrity (protected)

# GPSTk Development Workflow: Abridged Version
1. Get the code: `git clone https://github.com/SGL-UT/GPSTk.git`
1. [Create a "+ New Issue" in Github](https://github.com/SGL-UT/GPSTk/issues)
1. Update master `git checkout master; git pull origin/master`
1. Create a new feature branch: `git checkout -b issue_99 master`
1. Setup local tracking and push empty feature branch to remote server: `git push -u origin issue_99`
1. [Develop test code](https://github.com/SGL-UT/GPSTk/blob/master/TESTING.md)
1. Modify code, then git add and git commit on feature branch: `git add my_file.cpp; git commit my_file.cpp -m "Did stuff"`
1. Merge in any upstream changes from master to make the merge request easier. `git fetch; git merge origin/master`
1. Test the build before final push: `./build.sh -etv`
1. Push feature branch updates to central repository: `git push origin issue_99`
1. [Create a "+ New Pull Request](https://github.com/SGL-UT/GPSTk/pulls) and Assign it to Bryan Parsons to Review.
1. After the merge of the feature branch into master is approved, pull updates: `git checkout master; git pull`
1. If the branch was complete & removed, clean it up from your local repo: `git checkout master; git fetch -p; git branch -d issue_99`

# GPSTk Development Workflow: Detailed Version
1. Get the current version of the code
   * Keep the code on your network home (nightly backups), not on your local workstation (no backups!).
      * TIP: Use a single /git directory on your network home for all cloned local repos, easy organization (i.e. ~/git/repo_abc)
   * [Clone the repository](https://github.com/SGL-UT/GPSTk/wiki/How-to-Get-Started)
   * [Read the README](https://github.com/SGL-UT/GPSTk/blob/master/README.md)
1. Before coding, create a Github Issue
   * Before you start code, create an issue and a feature branch. Read on for details.
   * Create a Github issue for any new feature/program you want to develop/modify.
   * [Use the "+ New Issue" button found here](https://github.com/SGL-UT/GPSTk/issues)
1. Before coding create a feature branch
   * Create a feature branch, named after the issue created, before editing anything.
   * Create a separate feature branch for each line of development.
   * [HOWTO Create and Push a New Feature Branch](https://github.com/SGL-UT/GPSTk/wiki/How-to-Create-Feature-Branches)
1. Update code on a feature branch, never on master.
   * master branch is for integration, protected, and should always pass the automated nightly build test.
   * all development will be feature branches, which once complete, will be merged into master by a reviewer.
   * GitLab server side permissions will not allow your to push directly to master.
   * [HOWTO Edit a Feature Branch](https://github.com/SGL-UT/GPSTk/wiki/How-to-Edit-Feature-Branches)
1. Use git push to send your local commits to the central repository
   * Use git push only when you are ready to share or have your code reviewed by others.
   * [Merge master into feature branch before your push](https://github.com/SGL-UT/GPSTk/wiki/How-to-Edit-Feature-Branches)
   * Test the build before you push updates to the central repository.
   * [HOWTO Test the build](https://github.com/SGL-UT/GPSTk/wiki/How-to-Test-the-Build)

1. Use pull requests
   * Create a pull request for your feature branch when you want it merged into the master branch.
   * [Use the "+ New Pull Request" button found here](https://github.com/SGL-UT/GPSTk/pulls) and Assign it to Bryan Parsons to Review.
   * Wait for an ARL developer to review your feature branch and merge it.
   * After the pull request has been approved, the commit will be available with the next stable release pushed externally by ARL
   * [HOWTO Update master branch](https://github.com/SGL-UT/GPSTk/wiki/How-to-Update-Master)
   * If you need to keep and add to the feature branch, merge master onto the feature branch before making additional adds/commits to keep the branch up-to-date and reduce merge conflicts


# GPSTk Development Workflow: list of HOWTO Documents referenced throughout
1. [HOWTO Decide if your code should be moved into GPSTk](https://github.com/SGL-UT/GPSTk/wiki/Code-entrance-criteria)
1. [HOWTO Get Started](https://github.com/SGL-UT/GPSTk/wiki/How-to-Get-Started)
1. [HOWTO Update master branch](https://github.com/SGL-UT/GPSTk/wiki/How-to-Update-Master)
1. [HOWTO Commit](https://github.com/SGL-UT/GPSTk/wiki/How-to-Commit)
1. [HOWTO Create and Push a New Feature Branch](https://github.com/SGL-UT/GPSTk/wiki/How-to-Create-Feature-Branches)
1. [HOWTO Update and Push an Existing Feature Branch](https://github.com/SGL-UT/GPSTk/wiki/How-to-Edit-Feature-Branches)
1. [HOWTO Test the build](https://github.com/SGL-UT/GPSTk/wiki/How-to-Test-the-Build)
1. [HOWTO Rebase feature branch](https://github.com/SGL-UT/GPSTk/wiki/How-to-Rebase-a-Feature-Branch)
1. [HOWTO Resolve merge conflicts](https://github.com/SGL-UT/GPSTk/wiki/How-to-Resolve-a-Merge-Conflict)
1. [HOWTO Fetch directly from another user](https://github.com/SGL-UT/GPSTk/wiki/How-to-Fetch-from-Another-Developer)
 