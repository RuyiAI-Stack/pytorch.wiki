

# [Propose] how to maintain and use the repo

The repo is forked and needs to be rebased regularly, so we must use riscv-base rather than the main branch


## For developers

```
git checkout -b fix-xxx riscv-base
# fix
git commit
git push
```

## For admin

Checkout riscv-base with one specially tag
```
git checkout -b riscv-base 70d99e998b4955e0049d13a98d77ae1b14db1f45

# 70d99e998b4955e0049d13a98d77ae1b14db1f45 v2.11.0

git push origin riscv-base
```
then

```
git fetch upstream
git checkout riscv-base
git rebase upstream/main
```

### how to get tag
```
git ls-remote https://github.com/pytorch/pytorch.git refs/tags/v2.11*

```

# fix conflict

```
vimer@ci:~/vimer-work/git/pytorch/fork-ruyi-pytorch$ git status 
interactive rebase in progress; onto 3a5cb48e42e
Last command done (1 command done):
   pick 2023b4cf27f Add RISC-V Blocklist (#1)
Next commands to do (3 remaining commands):
   pick c50dab1af89 Fix test_float_to_int_conversion_nonfinite for RISC-V
   pick 8494bb1203a Skip test if no qengine
  (use "git rebase --edit-todo" to view and edit)
You are currently rebasing branch 'test-core-test' on '3a5cb48e42e'.
  (fix conflicts and then run "git rebase --continue")
  (use "git rebase --skip" to skip this patch)
  (use "git rebase --abort" to check out the original branch)

Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
        both modified:   test/run_test.py
        both modified:   test/test_linalg.py

no changes added to commit (use "git add" and/or "git commit -a")

git rebase --abort 

git branch -a
  main
* test-core-test

```
