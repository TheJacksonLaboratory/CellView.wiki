# Workflow overview

Say you want to add a new dataset or fix a bug.  We will follow the Git branch and PR workflow (a similar workflow is described in detail [here](https://gist.github.com/Chaser324/ce0505fbed06b947d962)).  The general model will be that you update your version of the master branch (think of it as the trunk), create a new branch from the trunk, make changes (grow your branch), and merge in the completed changes back into the master branch via a Pull Request.  We will go over each of these steps below.

## TL;DR
If you've done this before and you just want a refresher, here you go:
```bash
git clone https://github.com/TheJacksonLaboratory/CellView -b dev CellView-dev
cd CellView-dev

# add your new feature
git branch new_feature
git checkout new_feature
... make changes ...
git add changed_file1 changed_file2 ...
git commit -m "Added new feature XYZ..."

# check for new changes to master since you've been working on this feature
git fetch --verbose
git checkout master
git merge remotes/origin
# if any changes were made, you will need to rebase your commits of new_feature
git checkout new_feature
git rebase master

# push changes to remotes/new_feature
git push
```

Otherwise, see the steps detailed below.

## Step 1. Update your version of the master branch and create a new branch

If you don't have a local copy of the repo, clone it:

```bash
git clone https://github.com/TheJacksonLaboratory/CellView
```

### 1a. Update `master` and make a new branch

First enter the repo and update your copy of the master branch if it has changed since you have cloned it. *You can usually skip this step if you just cloned the repo and go straight to [making a branch](#1b-create-a-new-branch)*.
```bash
cd CellView

git checkout master
git fetch
git status
git merge
# alternatively, you can just use `git pull` which combines `fetch` and `merge`, but it is often safer to fetch first as it won't squash any changes you have made locally.
```
If you're up to date, you will get a message from both `status` and `merge` saying your local version of the repo is parallel to the remote version of the master branch.

### 1b. Create a new branch
Now you will create a new branch where you will add your changes.  First, list all the available branches.  Remote branches (those that only exist on github and not on your local machine) start with `remotes/origin/` whereas those that don't are your local branches.  Your current branch is marked with a `*`.
```bash
git branch -a
* master
  remotes/origin/master
```

Now add new branch for your new feature.  This can be named anything except master, but try to stick to something informative but concise; branch names can also have slashes (`/`) which are useful to add some metadata to your branch, e.g. `bug/missing_mlp_params` or `feat/random_forest`.  Here we create the feature branch `new_feature`.  Once you create the branch, it appears under `git branch -a` but to activate/enter it, you need to check it out with `git checkout`.
```bash
git branch new_feature
git branch -a
* master
  new_feature
  remotes/origin/master

git checkout new_feature
git branch -a
  master
* new_feature
  remotes/origin/master
```

If you ever need to delete a local branch, you can do so with the following snippet:
```bash
git branch -d new_feature
```

## Step 2. Add and commit your changes
Once your new branch is created, make changes to the project.  Once you have made changes, you need to add them to Git's tracking and commit those changes.  

### 2a. Tracking changes
A file is assigned to 1 of 2 states in Git: tracked and untracked.  Tracked files can have 1 of 3 substates:

* untracked:  files that are not part of your git repo
* tracked:  files that have been previously committed to your git repo
    * unmodified:  files that are the same since the last commit
    * modified:  files that have been modified since the last commit
    * staged:  files that are ready to be committed

When you first clone the repo, all files will be tracked and unmodified, but as you edit existing files, they transition to modified.  New files will initially be untracked and you must `add` them to the repo for them to be tracked and ultimately committed.  Note that all modified files do not have to be committed; that's why the staged state exists, so that you can select which of your modified files will enter a commit.

Git essentially works by storing "deltas" between file objects, so your main task is informing git what files are tracked, and if any tracked files have been modified.  If a file is already tracked and you don't change it, you don't have to worry about informing git about that file; tracked:unmodified files are tracked automatically.

Your tools to move files from one state to another, your tools will be `git add`, `git rm`, `git mv`, `git status`, `git commit`.

**`git add`** For adding new files (untracked -> staged) and updating modified files (modified -> staged):
```bash
git add new_file1 new_file2
```

**`git rm`** To remove files from tracking (tracked -> untracked):
```bash
git rm deleted1 deleted2
```

**`git mv` or `git add/rm`** To rename or point git to files that have been moved:
```bash
mv old_name new_name
git add new_name
git rm new_name
# these three lines are the same as
git mv old_name new_name
# which will both move the file and update the tracking info
```

**`git status`** To see what files are currently tracked, untracked, staged (ready to be committed), etc.  I've included several in-depth examples of `git status` below which will help elucidate the different tracked/untracked file states:
<details>
<summary>Click to expand <code>status</code> examples.</summary>

Commonly you'll add new files to the repo.  If you do so, they will start off as untracked:
```bash
$ vim new_file1      # edit new file
$ vim new_file2      # edit another new file
$ git status
Untracked files:
  (use "git add <file>..." to include in what will be committed)

	new_file1
        new_file2

nothing added to commit but untracked files present (use "git add" to track)
```

If you edit some existing files (like `README.md` or `LICENSE`) they will show as modified as they are already being tracked:
```bash
$ vim README.md
$ vim LICENSE
$ git status
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   README.md
        modified:   LICENSE

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	new_file1
        new_file2

no changes added to commit (use "git add" and/or "git commit -a")
```

You may want to only commit a few files (perhaps those that are all related to a common theme or specific change that is part of the branches objective).  To do so, you must first stage those files.  Staging an untracked file will change its status to tracked:staged;  staging a file that is already tracked:modified will change its status to tracked:staged.
```bash
$ git add README
$ git add new_file1
$ git status
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   README
        modified:   new_file1

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)

	modified:   LICENSE

Untracked files:
  (use "git add <file>..." to include in what will be committed)

	new_file2
```
Note that `new_file2` remains untracked and `LICENSE` remains tracked:modified but not staged.

</details>

### 2b. Committing your changes
Once you've added files you would like to commit, simply type

```bash
git commit
```

This will open up a commit message in the specified `$EDITOR` editor, likely `vi` by default`.  There you will be tasked with writing a commit message.  Standard formatting is as follows:

```
Summary of commit [50 characters]

Details of commit (can span
multiple lines and contain new line characters,
but try to keep each line less than 72 characters).

# Ignore following lines starting with `#` as they are ignored.
# Please enter the commit message for your changes...
```

When you save the commit message, the commit will be saved to your branch and you will have advanced your branch by one commit.  To abort the commit, simply enter a blank commit message (or `:q!` in `vi`).  If you have a quick commit to make, you can also type the commit message on the command line:

```bash
git commit -m "Short commit message"
```

### 2c. On commits
Features almost always consist of multiple commits.  You should try to make small, atomistic commits.  It's a pretty common tendency to add one large commit at the end of a very large update, but in theory, you should be making commits after every small task you complete so that you can easily roll back or discard changes.  For example, if you are adding a new classifier, you might do something like:

```bash
commit -m "added src/models/train_new_model.py"
commit -m "added src/models/predict_new_model.py"
commit -m "added requirements.txt preqs for new_model"
commit -m "added documents for new_model"
```
and depending on the size of your `py` files, you might break those down into modular commits.

### 2d. Oops commands
You made a mistake adding something you didn't want to add or committing a change you didn't mean to a commit. 
 Git provides ways to remedy these situations, but the commands are somewhat esoteric.  I've included remedies to some common mistakes below.  *Some of these commands end with `--`, which is a safety mechanism in case your file names are malformed.*
* **Undo stage (staged -> modified)**.  Useful when you want to undo a `git add` on a file you didn't mean to add right now
  ```bash
  git reset -q HEAD -- file_to_unstage 
  ```
* **Undo commit**.  Useful when you made a bad commit.  Note that you can't undo a commit if it has been pushed.
  ```bash
  git reset --mixed HEAD~
  ```
* **Undo delete**.  Useful when you accidentally `git rm`d a file. 
  ```bash
  git checkout HEAD -- removed_file
  ```
* **Amend commit**.  Useful if you made a typo or forgot to add something to the commit message.
  ```bash
  git commit --amend
  ```
* **Stop tracking**.  Sometimes you've added a file by mistake (wasn't in the .gitignore) and now you want git to stop telling you that it's modified or ready to be staged.
  ```bash
  git rm -r --cached -- file_to_not_track
  ```
* **You forgot to branch before making changes**.  Sometimes you really just want to make that one simple change and you forget to make a new branch before adding your changes and committing.  Have no fear, do either of the following:

  * If you recently pulled from `remote/master` and made your changes (< 8 hours), you can likely do the following 
[source](https://stackoverflow.com/a/2941598/1634191):
    ```bash
    git branch new_branch           # creates branch: local/new_branch up-to-date with local/master
                                    # note: you're still in branch: local/master
    git reset --soft HEAD^          # rewinds local/master to origin/master
                                    # HEAD^ HEAD~1 are equivalent for our working tree (as are HEAD^n HEAD~n)
    git checkout new_branch         # change to branch: local/new_branch
    git commit                      # re-enter your commit message
    git push (--set-upstream remote/new_branch)
    ``` 

  * Alternatively, this should always work [source](https://stackoverflow.com/a/21605987/1634191).  This way is consistent with the [definitive GitHub reference](https://blog.github.com/2015-06-08-how-to-undo-almost-anything-with-git/#once-more-with-branching).  Note that **you will lose all uncommitted changes** doing it this way.

    ```bash
    git stash                       # stores any uncommitted changes (if any)
    git checkout new_branch         
    git reset --hard origin/master  # rewinds local/master to origin/master, deleting uncommitted changes
    git checkout new_branch         
    git stash pop                   # restores those uncommitted changes from before (if any)
    git push (--set-upstream remote/new_branch)
    ```

## Step 3. Cleaning up and pushing your changes
Now that you have your new features committed, you want to push your local branch to a remote copy of that branch.  However, because Git is an asynchronous medium, new changes might have been pushed to the master branch since you branched off of it to start working on your feature!  

```
remote:    R1 --- R2 --- R3   <-|
  you branched ->  |            |- we need to reconcile these difference
local:            L2 --- L3   <-|
```

So before we push to the remote repository, we should first make sure your branch is current with the remote master branch.  To do this, we will `fetch` all changes from the remote branches and merge new changes from the remote master branch into a local master branch.

```bash
git fetch --verbose
git checkout master
git merge remotes/origin
# if any changes were made to master, we need to push those your commits of new_feature (rebasing our commits)
git checkout new_feature
git rebase master
```
Hopefully, we shouldn't be all working on the same files at one time, so we shouldn't run into any scenarios where we need to carefully merge two versions of the same file.  Most of the time, the `merge`/`rebase` will just update files that you haven't been working on.

Great, now we can go ahead and push our new local branch to the remote branch.
```bash
git push
```
Note, this will most likely result in a `warning/error` telling you to
```bash
git push --set-upstream remote/origin new_feature
```
which is fine.  Go ahead and do so.

## Step 4. Open a pull request
See this [GitHub page on Pull requests](https://help.github.com/articles/creating-a-pull-request/#creating-the-pull-request).

## Step 5. Reviewing a pull request
Similarly, see this [GitHub page on reviewing PRs](https://help.github.com/articles/requesting-a-pull-request-review/).

However, I have found that it is generally good practice to (in addition to reviewing the PR online), clone the repository branch to your local machine and run the code.  For example, if someone has made a PR adding new data files and a dataset, I would do the following:

    cd /tmp
    git clone git@github.com:TheJacksonLaboratory/CellView.git \
        -b BRANCH_NAME OPTIONAL_DESTINATION_DIR
    cd CellView
    make data

and see if anything blows up.  Look at any generated files, etc.

Additionally, PR reviews have plenty of space for comments so make sure you take advantage;  more communication is generally better!