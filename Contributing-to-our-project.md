# Welcome to the SWECC Website wiki!

New to open source? Nervous about Git? Read our tutorial below! Feel free to message Shiina and discord to request tutorials. 

### How to start working on a GitHub issue:
1. assign yourself to the issue to the issue on GitHub
2. If you have any questions on the issue, ask the person who opened it or consult the team
3. *Important!!* Create a new branch on the repository:
```
git checkout -b "your-branch-name"
// branch naming convention
// issueNum-name-component-details
// ex. 4-shiina-homepage-create-title-page
```
- This command will create or otherwise switch over to the specified branch
- make sure to follow the naming convention
4. Add your commits and changes here
5. make sure to merge main as you work on your branch
6. After you are done working, create a pull request on GitHub to merge your branch into the main branch. The main branch will only contain code that is working and what we want to deploy
7. At least one other person should look over your code and approve your pull request before you merge it into main
8. Check that your code is working on the main branch, then delete your branch if done using