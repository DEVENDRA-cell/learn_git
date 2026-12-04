version control tool used to track changes in code.
( version control means practice of tracking files)


git used : 
to track history.
collaborate.

github is website to store and manage code using git.

to save changes require add -> commit.

install git -> configuere git , for changes from git to github the details (git config --global user.name )

git clone , status.
(remote & local machine)

untracked , modified , staged(file ready to be commited) , unmodified.

git add . (/ filename)
git commit -m " message "

but it ll not be reflected in github, for that we have to push it.

git push origin main
(origin main is default path for github repo)

<!-- that was for after clone -->

<!-- for new folder in local  -->

git init 
(dir /ah to view .git)

after init , connect github repo . 

git remote add origin repo_link

<!--  on pushing to github , we can get that branch is master , so check branch , git branch , 
to rename it git branch -M new_branch_name . -->

git branch 
git branch -M main/dev

git push origin main/dev

<!-- instead of again git push origin main , better write git push -u origin main , it ll upstream origin main -->

<!--  so now write only git push -->
git push



<!-- better makegithub repo clone it and then do the changes -->



<!-- Branches :  --> (developer dont have to wait)

MERGE :

git branch
git branch -M new_name

create new branch
git checkout -b new_branch

to navigate 
git checkout branch_name

git branch -d branch_name
(to delete first swtich to other branch)
<!-- new content --> .. to merge


<!-- to merge  -->
1. by terminal 
2. by PR (pull req : let tell other abt changes u have done )

1. git diff branch_name
2. git merge branch_name

if changes via pr in github , now to show it in local repo,
git pull 



<!-- undoing changes -->

if added but not commited.


git reset , git reset file_name
(it ll be removed from commit list)


for commited changes.

git reset head~1   (for last commit reset)

check all commits via git log

take hash of commit.
git reset hash_val  ( will remove from git)

to get back to code
git reset --hard hash_val  ( will remove from vs vs code)

fork means rough copy of repo.

