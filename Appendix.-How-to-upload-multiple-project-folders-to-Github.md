How to upload an entire folder to github

1. First, create a github project 

2. Cloning a repository in command line
  $ git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY
  > Cloning into `Spoon-Knife`...
  > remote: Counting objects: 10, done.
  > remote: Compressing objects: 100% (8/8), done.
  > remove: Total 10 (delta 1), reused 10 (delta 1)
  > Unpacking objects: 100% (10/10), done.

3. cd into the directory where your folder is located
  type:

  git init
  git add <folder1> <folder2> <etc.>
  git commit -m "Your message about the commit"
  git remote add origin https://github.com/yourUsername/yourRepository.git
  git push -u origin master
  git push origin master

  >>>>>>>>>>>>
  c:\temp>cd angular

c:\temp\angular>git add auth-01-auth-component
warning: LF will be replaced by CRLF in auth-01-auth-component/.editorconfig.
The file will have its original line endings in your working directory
warning: LF will be replaced by CRLF in auth-01-auth-component/.gitignore.

c:\temp\angular>git commit -m "auth project"
[main 0a9918f] auth project
 78 files changed, 12008 insertions(+)
 create mode 100644 auth-01-auth-component/.editorconfig
 create mode 100644 auth-01-auth-component/.gitignore
 create mode 100644 auth-01-auth-component/README.md

c:\temp\angular>git remote add origin https://github.com/zhiguangg/angular.git
fatal: remote origin already exists.

c:\temp\angular>git remote add branch https://github.com/zhiguangg/angular.git

c:\temp\angular>git push -u branch master
error: src refspec master does not match any
error: failed to push some refs to 'https://github.com/zhiguangg/angular.git'

c:\temp\angular>git push -u branch main
Enumerating objects: 94, done.
Counting objects: 100% (94/94), done.
Delta compression using up to 4 threads
Compressing objects: 100% (90/90), done.
Writing objects: 100% (93/93), 121.14 KiB | 5.51 MiB/s, done.
Total 93 (delta 2), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (2/2), done.
To https://github.com/zhiguangg/angular.git
   9ea79b8..0a9918f  main -> main
Branch 'main' set up to track remote branch 'main' from 'branch'.

c:\temp\angular>git push branch main
Everything up-to-date

c:\temp\angular>