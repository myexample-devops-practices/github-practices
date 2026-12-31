git log --oneline

git reset --soft HEAD~1 (Only undo commits, remaining in staging area.)

git reset HEAD~1 (if you are not using flag it will use mixes by default.)

git reset --mixed HEAD~1 (Undo commits with remove from staging area too.)

git reset --hard HEAD~1 (Undo commits with remove staging area as well as working directory too.)