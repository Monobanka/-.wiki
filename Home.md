118@SP4-L45-C4 MINGW64 ~
$ git config --global user.name "Pavel"

118@SP4-L45-C4 MINGW64 ~
$ git config --global user.email astapenko.02042005@mail.ru

118@SP4-L45-C4 MINGW64 ~
$ mkdir Desktop/git_exe

118@SP4-L45-C4 MINGW64 ~
$ cd Desktop/git_exe

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe
$ git init
Initialized empty Git repository in C:/Users/118/Desktop/git_exe/.git/

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe (master)
$ git status
On branch master

No commits yet

nothing to commit (create/copy files and use "git add" to track)

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe (master)
$ git add .

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe (master)
$ mkdir hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe (master)
$ cd hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git init
Initialized empty Git repository in C:/Users/118/Desktop/git_exe/hello.txt/.git/

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt
$ ls

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ touch hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ ls
hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git status
On branch master

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        hello.txt

nothing added to commit but untracked files present (use "git add" to track)

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git add hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git add -A

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git status
On branch master

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
        new file:   hello.txt


118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git commit -m "Initial commit."
[master (root-commit) 0c009c9] Initial commit.
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git remote add origin https://github.com/NurikD/Exam-.git

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$  git push origin master
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 216 bytes | 216.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
To https://github.com/NurikD/Exam-.git
 * [new branch]      master -> master

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git clone https://github.com/NurikD/Exam-.git
Cloning into 'Exam-'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 3 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git branch Nurlo

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git branch
  Nurlo
* master

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git checkout Nurlo
Switched to branch 'Nurlo'

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ git add feature.txt
fatal: pathspec 'feature.txt' did not match any files

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ ls
Exam-/  hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ touch uzbpower.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ ls
Exam-/  hello.txt  uzbpower.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ git add uzbpower.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ git commit -m "New feature complete."
[Nurlo dde53b2] New feature complete.
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 uzbpower.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ git checkout master
Switched to branch 'master'

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git merge Nurlo
Updating 0c009c9..dde53b2
Fast-forward
 uzbpower.txt | 0
 1 file changed, 0 insertions(+), 0 deletions(-)
 create mode 100644 uzbpower.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git branch -d Nurlo
Deleted branch Nurlo (was dde53b2).
