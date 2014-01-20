This is the CloudFlare Go repository. We try to follow mainline as close
as possible but will backport safety critical bug fixes and low-impact
performance patches.

If you need to update the git repository, you can run the update.sh
script. This will clone the official Google Go mercurial repo and import
the changes into the git repo. The upstream branches will be imported
with the prefix upstream.

For cherry picking commits, do the following:

    git checkout -b cherrypick # throwaway branch
    gitk upstream/master...master # show all commits in upstream/master not in master
    # Right click on the commit and select cherry pick.
    # compile/test
    git checkout master
    git merge cherrypick
    git branch -d cherrypick
    git push
