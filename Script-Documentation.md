# mkclone
__Description__

Automatically creates a `git clone` in desired directory or directory path.
Note: must be used in a directory you want to add the clone in, and that directory cannot itself have a git repo.

__Usages__
- `~/Desktop/GitBasics/mkclone <directory> <remote_repo_url>`
- `~/Desktop/GitBasics/mkclone your/dir/path/ <remote_repo_url>`


# mkgit
__Description__

Automatically creates an empty local git repo when creating a new local project directory.

__Usages__
- `~/Desktop/GitBasics/mkgit <new_directory_name>`
- `~/Desktop/GitBasics/mkclone your/dir/path/<new_directory_name>`


# propergitfetch
__Description__

Performs git fetch process on a specified branch in specified repo.  Great for a local repo that have connections to multiple remote repos.

__Usages__
- `~/Desktop/GitBasics/propergitfetch`

__Important__

Must be used within a git repo.


# propergitpull
__Description__

Performs git pull process on a specified branch in specified repo.  Great for a local repo that have connections to multiple remote repos.

__Usages__
- `~/Desktop/GitBasics/propergitpull`

__Important__

Must be used within a git repo.


# quickpull
__Description__

Performs git pull process on a specified branch, assuming it is in `origin` repo, and it is a remote-tracking branch.

__Usages__
- `~/Desktop/GitBasics/quickpull`

__Important__

Must be used within a git repo.  Branch must also have been established as a remote-tracking branch.