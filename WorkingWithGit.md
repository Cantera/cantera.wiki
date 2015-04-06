# Migrating from Google Code git-svn mirrors:

The new `cantera` repository contains a longer history than the old mirrors of the Google Code subversion repository. This unfortunately means that the commit IDs of all commits have changed, which means that forked copies of the repository now require a bit of work to get their branches to line up. The following instructions should help with this migration, for users that have either cloned the git-svn mirror of the Google Code repository that was previously hosted as `github.com/Cantera/cantera.git` or that made their own git-svn mirror of the Google Code Subversion repository.

1. Make a backup copy of your existing Git repository. From the directory containing your
cantera source directory (assumed to be named 'cantera'), run:

        cp -a cantera cantera.bak
        cd cantera

   If anything goes terribly wrong in this migration process, you can simply restore the `cantera.bak` to its original state.

2. Fetch current versions of both the old and the updated remote repository.

   If you had cloned the old git-svn repository:

        git remote add cantera-svn https://github.com/cantera/cantera-svn.git

   Or if you have your own git-svn clone and need to add the new Github repository:

        git remote add github https://github.com/cantera/cantera.git

   The following instructions assume that you have two remotes: `cantera-svn` for the old repository and `github` for the new one, although you can name these anything you like. Now bring both repositories up-to-date:

        git fetch cantera-svn --prune
        git fetch github --tags --prune

3. Identify branches that you want to bring up to date, and their corresponding names
   in the new repository:

        git branch -a

4. For any branch that just needs to be brought up to date, check out your existing
   local branch `A` (e.g. `master`, `2.1-svn`):

        git checkout A

   Then, reset this branch to match the remote branch, and set it to track the remote
   branch:

        git reset --hard github/master
        git branch -u github/master

   If you want to rename your local branch to match the upstream branch:

       git branch -m 2.1-svn 2.1

5. For any branches with local modifications, identify the the commit `UA`
   in your original tree that is the most recent common ancestor of your branch
   `A` (e.g. `work`) and one of the upstream branches `B`  (e.g. `cantera-svn/master`,
   `cantera-svn/2.1-svn`). The following git command can be helpful in identifying this commit:

        git log --graph --abbrev-commit --pretty=oneline --decorate A B

   where `A` and `B` are the branch names. (I frequently find the sequence of
   arguments `log --graph --abbrev-commit --pretty=oneline --decorate` to be
   useful, and have it aliased to 'git k', as a text-mode analogue to the program
   'gitk') Then, find the corresponding commit (`UB`) in the new upstream tree
   using the commit message as a guide:

        git log cantera/B

   Now, rebase your branch onto the new tree (where `UA` and `UB` are the
   corresponding commit IDs):

        git checkout A
        git rebase --onto UB UA

6. For any branches with merge commits, you could do a piecewise version
   of the above rebase-onto strategy by creating temporary branches before your
   mergepoints and then repeating the merge, but I haven't tested this.
   Alternatively, you could try to simply rebase the whole branch as above,
   which would lose the merge structure but still leave the same end state.

7. If this is a clone of the previous git-svn mirror, you can now drop references to the old repository:

        git remote remove cantera-svn

8. If this is a git-svn clone of your own, you can drop references to the old SVN repository:

        git config --remove-section svn-remote.svn
        git config --remove-section svn
        rm -rf .git/svn

   and delete any branches/tags associated with the Subversion repository (all those listed by `git branch -r` that are not associated with a specific 'remote') e.g.:

        git branch -d -r MinGW_Port
        git branch -d -r trunk
        git branch -d -r one_lib
        git branch -d -r tags/v2.0.0
        git branch -d -r tags/v2.0.1
        ...

9. If you want to publish any of your locally-modified branches on Github, first fork the Cantera/cantera repository on Github, then add your copy as another remote, e.g.:

        git remote add origin git@github.com:yourgithubusername/cantera.git
        git fetch origin

   You can then push any modified branches you like to this repository:

        git push origin myawesomebranch

   or set up any of your branches to track this repository instead of Cantera/cantera:

        git branch -u origin/master master
