# Creating this repo

1. I ran `ng new angular-demo-workflow` on my desktop
2. Inside `angular-demo-workflow` I ran `git init`
3. I then ran `git add .` to add all the files from the angular app
4. Then I ran `git commit -m "first commit"` to commit the files locally
5. I created the repo here on GitHub 
6. Back on my desktop I ran `git remote add origin https://github.com/roblarsen/angular-workflow-demo.git`
7. Then I ran `git push -u origin main` to push the new code and set the correct upstream
8. Turning back to GitHub, I turned on Dependabot alerts, in Settings > Security and Analysis
9. I then went to Settings > Branches and added a series of "Branch Protection Rules"
   * Require pull request reviews before merging
   * Require status checks to pass before merging
   * Require branches to be up to date before merging
10. I created codeql-analysis.yml
11. I added it as a required status check
12. I added dependabot.yml, dependabot configuration
13. I set up the template files
14. I set up a stub publish workflow (that doesn't run the npm publush command)


