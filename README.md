## multigit

A tool for managing multiple git repos.

* In your project (perhaps itself a git repo) we assume a folder (default name = `git`) with subfolders being themeselves git repos, as in

```
git/cachemir/.git:
git/kilograms/.git:
git/massimo_cpp/.git:
git/massimo/.git:
git/memoized_koinapy_wrapper/.git:
git/prosit_timsTOF_2023_wrapper/.git:
```

* Call `get_commits test.tsv` to scan that folder and produce branches in a tsv format:

```
#name   url     type    value
cachemir        git@github.com:MatteoLacki/cachemir.git commit  7f20b03127539f64bb9cbbb2c888394974676d56
kilograms       git@github.com:MatteoLacki/kilograms.git        commit  b9f01a4ac697d92150c51d634007707a03f7ca9f
massimo git@github.com:MatteoLacki/massimo.git  commit  237259d47b23666df1856889451e62d1f38a913f
massimo_cpp     git@github.com:michalsta/massimo_cpp.git        commit  46194d326fd4b0f1515d4708573532ddb8891869
memoized_koinapy_wrapper        git@github.com:MatteoLacki/memoized_koinapy_wrapper.git commit  bdc153c94216569a570b393209fba9e616f3dce3
prosit_timsTOF_2023_wrapper     git@github.com:MatteoLacki/prosit_timsTOF_2023_wrapper.git      commit  14a87427d7b0235069984463a6e1164b1b5deafd
```

First row contains the names of columns.
It is followed by rows that serialize info about git repo in the folder.
Column `value` contains the commits of each project and `type` simply word `commit` in case of the `get_commits` outputs. In case of script `get_branches`, those are replaced by branch name and `branch` respectively.

Tool `apply_snapshot` takes the tsv file from either script above and populates a folder (`git` by default) with projects cloned from the addresses in the file, setting commits/branches to the provided ones.

Do not expect any error handling: it's still bash and I have a finite patience for vibe coding.

Best wishes,

your sincerely,

dev.