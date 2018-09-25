HOWTO Rebase a Feature Branch
=============================

Simple Recipe:
1. Don't do it!
2. Merge instead.

Detailed Recipe:
1. The Golden Rule of Rebase: Never rebase after your have shared the branch with others
   * It is far too easy to screw things up if you rebase on a "public" branch, i.e. one visible to others
   * If you have never pushed the feature branch, then it's okay to rebase
   * After you have shared, always do a merge, not a rebase
1. Update the master branch
   * `git checkout master`
   * `git pull`
2. Checkout the feature branch
   * `git checkout feature1`
3. Rebase
   * `git rebase master feature1`
4. Push
   * Be careful! The use of "--force" in the following push will over-write the remote tracking branch with the rebased version, so if other people are working on this feature branch, bad things will happen.
   * `git push --force origin feature1`
