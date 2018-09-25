HOWTO Review Feature Branches
=============================
Assuming someone else has created a feature branch called test_branch and pushed it to the central repos on the GitLab server.

# Gitlab-CI Web Method
1. **Open Merge Request**  
![image](/uploads/4d754ea8ffa74617f85045e1b4070837/image.png)
  
1. **Click on Changes to Review Code Changes and add Code Comments**  
![image](/uploads/84f682e7ecc5858ae4b35f5a2f972aa5/image.png)
  
1. **Click on Builds to view build and test results**  
![image](/uploads/2ca566dcf082c6ef414e1613f629b811/image.png)
  
1. **Click on Merge button to Merge with successful build or immediately**  
![image](/uploads/a080424d3e01a0ba31a607067ec8b637/image.png)
  

# Command Line Method  
Simple recipe:  
1. Fetch all updates: `git fetch --all`
1. Find the name of the branch to review: `git branch -rv` 
1. Setup local tracking and checkout the branch: `git checkout test_branch`

Detailed recipe:  
1. update your local repos, fetching all feature branches
   * `git fetch --all`
   * Alternatively, if you really only want to fetch a single feature branch: `git fetch origin test_branch:refs/remotes/origin/test_branch`
1. Inspect the remote tracking branches to make sure the feature branch is there
   * `git branch -rv`
1. Create a local tracking branch to track the remote tracking branch
   * `git branch --track test_branchremotes/origin/test_branch`
   * this step is not really needed unless you have branch name collisions
1. Confirm that your local branch is tracking the remote branch
   * `git branch -vv`
1. Checkout the local tracking branch
   * `git checkout test_branch`
1. Diff the local feature branch against the local master branch
   * `git diff master test_branch`
1. If this review is part of a merge request, and you have finished reviewing the feature branch, go to GitLab and approve merge request.
1. If after your initial review, the original developer of the feature pushes additional updates to the feature branch, you need to fetch all those updates to review them:
   * `git fetch --all`
   * `git checkout test_branch`
   * `git merge origin/test_branchtest_branch`
1. Once the merge request has been approved on the remote server, that feature branch will be merged into master branch, and then deleted. After this happens, you'll want to prune the feature branch from your local repository:
   * `git fetch --prune`
   * `git branch -d test_branch`

