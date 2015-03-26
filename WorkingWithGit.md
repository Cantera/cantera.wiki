# Migrating from Google Code git-svn mirrors:

The new `cantera` repository contains a longer history than the old mirrors of the Google Code subversion repository. This unfortunately means that the commit IDs of all commits have changed, which means that forked copies of the repository now require a bit of work to get their branches to line up. The following instructions should help with this migration.

1. Clone your existing Git repository. From the directory containing your
cantera source directory (assumed to be named 'cantera'), run:

        git clone cantera canteratest
        cd canteratest

2. Fetch the updated remote repository:

        git remote add unifiedtest git@github.com:speth/cantera.git
        git fetch unifiedtest

3. For any branch that just needs to be brought up to date, check out your local
   branch, reset it to match the remote branch, and set it to track the remote
   branch:

        git checkout master
        git reset --hard unifiedtest/master
        git branch -u unifiedtest/master

4. For any branches with local modifications, using your original working tree,
   identify the the commit (`UA`) that is the most recent common ancestor of
   your branch (`A`) and one of the upstream branches (`B`) (e.g. master, 2.1). The
   following git command can be helpful in identifying this commit:

        git log --graph --abbrev-commit --pretty=oneline --decorate A B

   where `A` and `B` are the branch names. (I frequently find the sequence of
   arguments `log --graph --abbrev-commit --pretty=oneline --decorate` to be
   useful, and have it aliased to 'git k', as a text-mode analog to the program
   'gitk') Then, switch back to the new repository and find the corresponding
   commit (`UB`) in the new upstream tree, using the commit message as a guide.
   Now, rebase your branch onto the new tree (where `UA` and `UB` are the
   corresponding commit IDs):

        git checkout A
        git rebase --onto UB UA

5. For any branches with merge commits, I think you could do a piecewise version
   of the above rebase-onto strategy by creating temporary branches before your
   mergepoints and then repeating the merge, but I haven't tested this.
   Alternatively, you could try to simply rebase the whole branch as above,
   which would lose the merge structure but still leave the same end state.
