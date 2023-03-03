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