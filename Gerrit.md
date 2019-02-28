# Why not continuing to only use e-mails?

The idea of using a web service like Gerrit would be to help sharing and reviewing patches-set, especially long ones, the ones that takes time before being merged and the ones that need a lot of _back-and-forth_. That's typically what we have in this kind of projects when new "features" need to be developed. It is less needed for projects in maintenance phases (like the [current MPTCP version](https://github.com/multipath-tcp/mptcp)).

Of course, it is still possible to propose Change by using `git send-email` if needed.

# Why Gerrit?

[Gerrit](https://www.gerritcodereview.com/) is quite popular and it is possible to have a free service mirroring changes on the existing Github repo thanks to [gerrithub.io](https://gerrithub.io). It is possible to quickly see all discussions related to the same patch having different versions, see only the differences between any versions of the same patch, add different rules to avoid Git manipulation errors but mainly, it is **easy to use** when everything is setup:

``` bash
git checkout -b <MY_BRANCH> origin/for-review
git commit -s
git review     ## instead of 'git send-email'
```

# Setup Gerrit

There are two actions to do once: setup GerritHub and setup your local Git repo

## GerritHub

You can setup your account on GerritHub using your Github account: https://gerrithub.io/login/
* `DEFAULT` access if you want to do some code contributions
* or `Reviewer` if you want to start by reviewing existing proposition of code.

## Local Git Repo

### In short:
```bash
GITHUB_NICKNAME=<TODO>
```
```bash
git clone ssh://${GITHUB_NICKNAME}@review.gerrithub.io:29418/multipath-tcp/mptcp_net-next && scp -p -P 29418 ${GITHUB_NICKNAME}@review.gerrithub.io:hooks/commit-msg mptcp_net-next/.git/hooks/
cd mptcp_net-next
git config --local --add gitreview.username ${GITHUB_NICKNAME}
cat <<EOF > .gitreview
[gerrit]
host=review.gerrithub.io
port=29418
project=multipath-tcp/mptcp_net-next
defaultbranch=for-review
EOF
```
```bash
# sudo pip install git-review ## or check https://www.mediawiki.org/wiki/Gerrit/git-review
```

### With explanations:

You now need to clone the Git repo with a Git Hook and optionally write a `.gitreview` file:

* You can clone the repo using HTTP `git clone https://review.gerrithub.io/multipath-tcp/mptcp_net-next` but if you want to contribute, you will prefer having the SSH access:

```bash
git clone ssh://<YOUR GITHUB NICKNAME>@review.gerrithub.io:29418/multipath-tcp/mptcp_net-next
```

* You now need to get a Git Hook to automatically add a `Change-Id:` line in your commit. It is used by Gerrit to identify a patch: if you send a new version of your patch, the SHA will be different but this ID in the commit message will help Gerrit to know that it is a new version of an existing patch.

```bash
scp -p -P 29418 <YOUR GITHUB NICKNAME>@review.gerrithub.io:hooks/commit-msg mptcp_net-next/.git/hooks/
```

* Note that you can get one command to do the `git clone` and get the Git Hook by looking at this page: https://review.gerrithub.io/admin/projects/multipath-tcp/mptcp_net-next

* (optional) it can be interesting to install and setup [git-review](https://docs.openstack.org/infra/git-review/installation.html) tool to easily send/download patches to/from Gerrit. The setup is easy, use `git review -s` or:

  * Write your Github nickname in your `.git/config`: `git config --local --add gitreview.username <YOUR GITHUB NICKNAME>`
  * At the root folder of your Git project, you can add a `.gitreview` file containing:
```java
[gerrit]
host=review.gerrithub.io
port=29418
project=multipath-tcp/mptcp_net-next
defaultbranch=for-review
```

That's it!

# Getting the notifications

You will automatically receive notifications when you are involved in a Change (as a reviewer, if you are in cc, etc.). But you can also ask to be notified when any new Changes are created for our project by going to: https://review.gerrithub.io/settings/#Notifications
* `multipath-tcp/mptcp_net-next` is the project name
* then click at least on `Changes`).

# Typical use-cases / workflow

The workflow is basically the same as before but instead of using `git send-email`, `git review` will be used.

## New patch-set

You are starting a new feature:

```bash
git checkout -b my_branch for-review
(...)                 # work here
git add -u <...>
git commit -sm "foo"  # Change-Id has been added
(...)                 # create more commits if needed
git review for-review # new Change created, by default the target branch is `master` if you didn't set a .gitreview file
```

## Update an existing one

You previously send a first version of your patch-set but you now want to update these patches:

```bash
git checkout my_branch
git commit --amend    # or `git rebase -i <...>` as before
git review for-review # Changes have been updated, by default the target branch is `master` if you didn't set a .gitreview file
```

## Download a change

To download a change created or updated by someone else, e.g. the ID [436386](https://review.gerrithub.io/c/multipath-tcp/mptcp_net-next/+/436386/1):

```bash
git review -d 436386
```

## Rebase and rework at the same time

If you need to rebase your work and send a new version, ideally and to help reviewers, it is better to do that in two phases not to compare two versions with two different bases:

```bash
git checkout my_branch

# step 1: rebasing the work
git rebase origin/for-review
git review --work-in-progress  # change will be marked as WIP and "rebased"

# step 2: doing extra modifications
git commit --amend             # or `git rebase -i <...>` as before
git review --ready             # WIP mark will be removed
```

## New patch-set on top of someone else's changes

There are two cases here: either these other changes are already in our Gerrit or changes have been published somewhere else (e.g. RFC for net-next)

### On top of someone else's changes already in Gerrit

Simply create your new commits like you would on top of `for-review` but download the other changes first:

```bash
git review -d 436386  # instead of something like: git checkout -b my_branch for-review
(...)                 # work here
git commit -s         # create more commits if needed
git review for-review # new Change created on top of Change 436386, by default the target branch is `master` if you didn't set a .gitreview file
```

### On top of other RFC changes (not in Gerrit)

The easiest way is to also add these other commits in your development branch you publish in Gerrit:

```bash
git am <patch>                 # or cherry-pick or pull ...
git commit --amend --no-edit   # to add the Change-Id for Gerrit
(...)                 # work here
git commit -s         # create more commits if needed
git review for-review # new Changes created including the ones from other people
```

Note: if you have a bunch of commits where the Change-Id is missing, you can use this command:

```bash
cp .git/hooks/commit-msg /tmp
git filter-branch -f --msg-filter 'git log -1 --pretty=%B $GIT_COMMIT > msg.txt; /tmp/commit-msg msg.txt; cat msg.txt; rm msg.txt' <LAST_COMMIT_IN_A_PUBLISHED_BRANCH>..HEAD
```

## Helpful Hints

Note: it is also possible to use the `--private` mode with Gerrit

## Different branches on `mptcp_net-next` repo

- `master` → like multipath-tcp/mptcp's `mptcp_trunk` branch but with less features
- `net-next` → sync of Dave's net-next
- `t/upstream` → top of the tree containing our changes on top of net-next
- `t/*` → other topic: correspond to one commit we want to send upstream (`.topdeps`: parent topic(s) ; `.topmsg`: commit message)
- `export` → an export of the tree on top of net-next: what we should send upstream
- `for-review` → same as t/upstream but without TopGit files: can be use as a base and target for your reviews