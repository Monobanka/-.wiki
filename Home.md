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

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe (master)
$ git status

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe (master)
$ git add .

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe (master)
$ mkdir hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe (master)
$ cd hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git init

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt
$ ls

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ touch hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ ls
hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git status

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git add hello.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git add -A

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git status


118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git commit -m "Initial commit."

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git remote add origin https://github.com/NurikD/Exam-.git

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$  git push origin master

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git clone https://github.com/NurikD/Exam-.git

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git branch Nurlo

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git branch

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git checkout Nurlo

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ git add feature.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ ls

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ touch uzbpower.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ ls

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ git add uzbpower.txt

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ git commit -m "New feature complete."
118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (Nurlo)
$ git checkout master
Switched to branch 'master'

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git merge Nurlo

118@SP4-L45-C4 MINGW64 ~/Desktop/git_exe/hello.txt (master)
$ git branch -d Nurlo
