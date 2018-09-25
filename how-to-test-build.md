How To Test the Build
=====================

When to test the build:
   * Before a git commit
   * Before a git push

How to test the build:
1. Pull all updates and build the GPSTk.
   * `cd $HOME/git/gpstk`
   * `git checkout master`
   * `git pull`
   * `git checkout target_branch`
   * If updates pulled into master - `git merge master`
   * `rm -rf $HOME/.local/gpstk`
   * `./build.sh -etucpv`
   * `export LD_LIBRARY_PATH=$HOME/.local/gpstk/lib:$LD_LIBRARY_PATH`
1. Make sure you are not unintentionally linking against an old system installed libraries.
   * `ldd $HOME/.local/gpstk/lib/libgpstk.so`



