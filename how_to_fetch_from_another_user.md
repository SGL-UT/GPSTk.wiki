HOWTO: fetch commits and branches directly from another user
=============================================================
Perhaps a co-worker has been working on a new feature branch in their local repo, but has not yet pushed that branch to the central repo on the GitLab server:

* go to the root path of your git repo: `$ cd $HOME/git/sgltk`
* add a new remote for your co-worker's repo: `$ git remote add little /home/littlej/dev/gpstk`
* fetch all updates from your co-worker's repo: `$ git fetch —all`
* list all branches, looking for the new one: `$ git branch -av`
* checkout an un-pushed feature branch to inspect: `$ git checkout unpushed_feature`
