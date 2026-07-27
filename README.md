# 1. Create a README file so the repository is not empty
echo "# index.html" >> README.md

# 2. Turn your project folder into a Git repository
git init

# 3. Track your index.html and all other project files
git add .

# 4. Save your tracked files with an initial message
git commit -m "first commit"

# 5. Make 'main' the name of your primary branch
git branch -M main

# 6. Link your local folder to your empty GitHub repository
git remote add origin https://github.com

# 7. Push your 'main' branch up to GitHub
git push -u origin main

# 8. Create your new 'production' branch locally
git checkout -b production

# 9. Push your new 'production' branch up to GitHub
git push -u origin production
