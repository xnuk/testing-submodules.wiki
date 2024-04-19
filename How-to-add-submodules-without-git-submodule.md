## Make `.gitmodules` file
See [`man 5 gitmodules`](https://git-scm.com/docs/gitmodules) for more information.
```gitconfig 
[submodule "submodule-name"]
## path should not end with slash
path = path/to/submodule
url = git@github.com:user/repo.git
branch = branch-name

## example values are *not* the git defaults, just personal preferences.
# shallow = true
# update = checkout
# fetchRecurseSubmodules = true
```

### Parsing `.gitmodules` or `.gitconfig`-like files
```sh
git config --list --file /path/to/.gitmodules
# append --null for programming
```

## Add submodule
```
git add .gitmodules

git clone git@github.com:user/repo.git path/to/submodule
git add path/to/submodule
```

### Add submodule without any network request, knowing commit hash
```sh
git update-index --add --cacheinfo 160000,COMMIT_HASH,ABSOLUTE_PATH_TO_SUBMODULE
#                                   ^ 160000 is a folder permission
```