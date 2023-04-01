# mkclone
__Description__

Automatically creates a `git clone` in desired directory or directory path.  Also automatically opens up the folder if you have VSCode or Nova as default text editor for Git.
Note: must be used in a directory you want to add the clone in, and that directory cannot itself have a git repo.

__Usages__
- `mkclone <directory> <remote_repo_url>`
- `mkclone your/dir/path/ <remote_repo_url>`


# mkgit
__Description__

Automatically creates an empty local git repo when creating a new local project directory.  Also automatically opens up the folder if you have VSCode or Nova as default text editor for Git.

__Usages__
- `mkgit <new_directory_name>` if already in directory of choice
- `mkgit your/dir/path/<new_directory_name>` otherwise


# propergitfetch
__Description__

Performs git fetch process on a specified branch in specified repo.  Great for a local repo that have connections to multiple remote repos.  (Yes, all you need to do is type this one word in your terminal.)

__Usages__
- `propergitfetch`

__Important__

Must be used within a git repo.


# propergitpull
__Description__

Performs git pull process on a specified branch in specified repo.  Great for a local repo that have connections to multiple remote repos.  (Yes, all you need to do is type this one word in your terminal.)

__Usages__
- `propergitpull`

__Important__

Must be used within a git repo.


# quickpull
__Description__

Performs git pull process on a specified branch, assuming it is in `origin` repo, and it is a remote-tracking branch.  (Yes, all you need to do is type this one word in your terminal.)

__Usages__
- `quickpull`

__Important__

Must be used within a git repo.  Branch must also have been established as a remote-tracking branch.


# qreb
__Description__

Automates interactive rebasing of a branch of your choice onto `main` branch.

__Usages__
- `qreb`

__Important__
Must be used within a git repo.


# mkbare
__Description__

Automates process of creating a new local bare repository from a local project folder.  Gives instructions for configuration where needed.

__Usages__
- `mkbare <new_folder_name_or_path>`

__Important__
- Can technically use this command anywhere, but probably best practice to use the command in the project folder where you want to create the bare repository folder.  The project folder itself becomes the corktree, and is the parent directory to the bare repository.
- You will need to take note of last instruction the command gives you before restarting the terminal or computer to finalize configuration of the bare repository.


# bareclone
__Description__

Automates process of creating a local bare repository from cloning another local or remote repository.

__Usages__
- bare clone <new_folder_name_or_path> <existing_folder_name_or_path>

__Important__
- Can be used anywhere in the filesystem that you want to create your bare repo in
- The second argument can be the name or path of a folder with a Git repo on your local machine, or a remote Git repo on a service such as GitHub, BitBucket, GitLab, etc.



# localclone
__Description__

Automates process of cloning a local project folder containing a Git repo, such that the original repo is now the `origin` remote repo for the cloned project folder.

__Usages__
- `localclone <new_folder_name> <original_folder_name>`

__Important__
- Creates clone in the same directory that the original folder is in.


# openrepo
__Description__

Opens up an existing repo on local machine at a particular branch.  If specified branch does not exist, the branch is created.  Right now supports automatic opening only for VSCode and Nova editors.  Otherwise just switches repo to another branch.

__Usages__
- `openrepo <existing_repo_name_or_path> <branch_name>`

__Important__
- Can use this command in current repo or anywhere else.


# viewbranches
__Description__

Lists all connected remote repos, local branches, and pulled remote branches for a specified local repo.  Breaks up all branches into those that are merged and unmerged.  Also allows user to see which type of branch they are viewing on the local machine when they `git checkout` or `git switch`.

__Usages__
- `viewbranches <folder_name_or_path>`

__Important__
- Can use this command in current repo or anywhere else.