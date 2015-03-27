# Migrating from Google Code git-svn mirrors:

The new `cantera` repository contains a longer history than the old mirrors of the Google Code subversion repository. This unfortunately means that the commit IDs of all commits have changed, which means that forked copies of the repository now require a bit of work to get their branches to line up. The following instructions should help with this migration.

1. Make a copy of your existing Git repository. From the directory containing your
cantera source directory (assumed to be named 'cantera'), run:

        cp -a cantera canteratest
        cd canteratest

2. Fetch the updated remote repository:

        git remote add unifiedtest git@github.com:speth/cantera.git
        git fetch unifiedtest

3. Identify branches that you want to bring up to date, and their corresponding names
   in the new repository:

        git branch -a

4. For any branch that just needs to be brought up to date, check out your existing
   local branch `A` (e.g. `master`):

        git checkout A

   Then, reset this branch to match the remote branch, and set it to track the remote
   branch:

        git reset --hard unifiedtest/master
        git branch -u unifiedtest/master

5. For any branches with local modifications, identify the the commit `UA`
   in your original tree that is the most recent common ancestor of your branch
   `A` (e.g. `work`) and one of the upstream branches `B`  (e.g. `orign/master`,
   `origin/2.1`, assuming `origin` is the name of your old remote repository).
   The following git command can be helpful in identifying this commit:

        git log --graph --abbrev-commit --pretty=oneline --decorate A B

   where `A` and `B` are the branch names. (I frequently find the sequence of
   arguments `log --graph --abbrev-commit --pretty=oneline --decorate` to be
   useful, and have it aliased to 'git k', as a text-mode analogue to the program
   'gitk') Then, find the corresponding commit (`UB`) in the new upstream tree
   using the commit message as a guide:

        git log unifiedtest/B

   Now, rebase your branch onto the new tree (where `UA` and `UB` are the
   corresponding commit IDs):

        git checkout A
        git rebase --onto UB UA

6. For any branches with merge commits, I think you could do a piecewise version
   of the above rebase-onto strategy by creating temporary branches before your
   mergepoints and then repeating the merge, but I haven't tested this.
   Alternatively, you could try to simply rebase the whole branch as above,
   which would lose the merge structure but still leave the same end state.
