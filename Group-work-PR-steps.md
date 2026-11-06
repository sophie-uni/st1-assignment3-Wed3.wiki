1, Pull the latest version from main
* git pull

2, create own local branch
* git switch -c xxxxxx(a name of branch)

3, check you are in your own branch
* git status

If you are in the branch ‘Main’, switch to own branch
* git switch xxxx(your branch name)

4, work on your file

5, Check (git status) your work, then commit and push your branch
* git status
* git add README.md stage06\stage06_activities_and_evidence.md
* git status
* git commit -m “write what you have done, keep it simple”
* git push origin xxxxx(your branch name)

6, go to Github, compare and create a pull request

7, ask Sophie to approve and merge to Main

8, get confirmation from Sophie the merge done, back to your PyCharm, switch to main
* git switch main

9, Get Main’s latest and confirm
* git pull

10, delete your own branch
* git branch -d xxxxxx(your own branch name)

11 Check only main branch left
* git branch

12 push branch deletion to Github
* git push origin --delete xxxxxx(your own branch name) 