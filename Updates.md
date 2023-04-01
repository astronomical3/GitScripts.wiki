# 04-01-2023

I just found some really good tutorials on how to initialize and use a bare repository, and have now a bit of better understanding of the concept of bare repositories.  As such, I rewrote the `mkbare` command to be about creating a totally new bare repository for a project folder, and just trying to simplify the process for all, because it does take quite a few steps, and you would need to navigate between your terminal and the `.bashrc` and `.zshrc` configuration files to get in your alias, or write out a long command line to transfer the alias command to those files.  The only thing that is important is that before restarting your terminal/computer to finally add in the alias, you would need to take a note about the last instruction for configuring the bare repo.

Also, I quickly rewrote the new functionality for the `bareclone` script.  It now can automate the process of creating a local bare repo ANYWHERE you wish on the filesystem, and can allow for cloning either from a local repo or a remote repo.

Finally, I can see the new purpose now for the `localclone` script.  Originally, you would need to be in the same directory where your original repo was to clone the repo.  But now, I understand you can clone local repos anywhere in the filesystem.

**Lastly, I made so many corrections to the README and some scripts all across the place, I needed to make a new `main` branch and rewrite my Git history to this `main` branch, using an orphan branch.**  That way, when more people clone and download this repo, they will have an accessible, easy-to-read history of the first files that started this project.  If you are interested in the older, somewhat jumbled original history of these first files, you are free to checkout the `old_history` branch and check the `git log` there.  That branch is basically just an "archive branch" now.  I just believed that using an orphan branch and creating a smaller log would be necessary in order to ensure a clean, concise history of the project, while still not starting ENTIRELY from scratch.

---
# 03-29-2023

I just recently had some configurations done that have changed the display of the output of some commands such as `git branch`, and immediately thought of my `viewbranches` program.  I still want people who use that program to be able to have their branches listed and organized on one screen, so I started modifying that.  I may need to look into some of the other programs that use `git branch` in there, so they can modified to behave well.

---
# 03-11-2023

I know I personally use `main` as the default name for my main codebase branch in Git and GitHub (that functionality came in Git version 2.28, released July 2020).  Of course, I am sure there are those who have older versions of Git that work well for them, but do not allow their global default branch name to be changed, and instead they use the old `master` branch.  

As a result, since this is a public repo, and the scripts are open-source, you can either fork & clone this repo, or download the .zip folder of this repo, and change the `default_branch` variable in `qreb` to whatever default branch name you usually use in your repos (e.g. `master`, `default`, etc.).

From this point on, I will try to remember to set a `default_branch` variable for any scripts where main codebase branches will be involved.

Additionally, I added some functionality to the remote repo name parse (for `mkclone`) such that now one can clone via HTTPS or SSH on GitHub, GitLab, or Bitbucket.

---
# 03-10-2023

Added yet another script, `viewbranches`, where a Git user can view connected remote repo and branch information, particularly about whether a branch is local or remote, and merged or unmerged, in one command.  A Git repo user or administrator can now get a quick view of some important branching and remote information (e.g. new branches made, new remote connections, merged branches that need to be deleted, etc.).  It was a very easy to code script, to be honest!

Also, needed to make my scripts backward compatible (e.g., use the older `git checkout` instead of `git switch` to switch branches and create new ones), so as to make these scripts compatible with any system using older Git versions.

---
# 03-08-2023

I added a script, `openrepo`, where if a Git user configures their default editor as VSCode or Nova, the user can automatically open an existing local project folder and its Git repo at a particular branch.  If the specified branch does not yet exist, the branch is created and switched there at opening.

If the user does not currently have VSCode or Nova configured as their default editor, the script then acts to simply switch the repo to a branch.

---
# 03-05-2023

I added 3 more scripts today: `mkbare`, `bareclone`, and `localclone`.  Probably good for any workflows requiring a bare repository across a special network that is NOT yet published on a repo site, such as GitHub, Bitbucket, GitLab, Gerrit, and the like.  Also, a couple of days before, I had created a quick rebase (`qreb`) command for rebasing a branch onto the `main` branch.

---
# 03-03-2023

I finally figured out how to get my GitScripts on $PATH so that I can call them from anywhere on my system, like any other Linux command.  After adding the directory path in the Bash Profile, I just needed to restart my computer!  I'm only starting to learn Bash scripting, but now I know how to go about this with future scripts I make.

---
# 03-01-2023

Updated `mkgit` and `mkclone` such that the new local folder can be opened automatically in VSCode and Nova editors.

---
# 02-25-2023

Hello, world!  Welcome to my GitScripts project, where I want to help create scripts where you can automate some of your most common, yet extremely mundane, Git workflows, such as:
- Creating a new local project folder and empty Git repo
- Creating a local clone of a remote Git repo you want to use
- Fetching or pulling changes into a local branch
- And so on!!!

Right now, I have written this scripts in `bash`, so you will need to have a computer whose terminal can support the `bash` shell, and use that shell to use these scripts.  Also, right now, when you download the repo to your computer, please try putting it in a directory that you can remember easily, e.g. Desktop.

If you have any idea of a common set of tasks you have to perform repeatedly while on Git, or if you have any problems using please let me know by sending in an issue [here](https://github.com/astronomical3/GitScripts/issues).  

I hope to create more scripts soon.

Have fun with these scripts!  :)

Astro