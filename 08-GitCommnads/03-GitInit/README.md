# Step 1: Create README.md
echo "# My-Project" >> README.md

# Step 2: Initialize Git repository
git init

git init -b main

# Step 3: Add README.md to staging
git add README.md

# Step 4: Commit changes
git commit -m "first commit"

# Step 5: Rename branch to main
git branch -M main

# Step 6: Connect GitHub remote repository
git remote add origin https://github.com/USERNAME/REPOSITORY.git

# Step 7: Push code to GitHub
git push -u origin main