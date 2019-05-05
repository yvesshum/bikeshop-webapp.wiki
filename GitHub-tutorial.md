# Hi! Here's a rough guide to using GitHub for our project!

## Set up (I'm sure you know this already) 
```bash 
git clone https://github.com/yvesshum/bikeshop-webapp/
```
This will clone the entire git repository to wherever your terminal path is 

By default, the branch will be **master** 

## Basics
### Note:
* Make sure to `git pull` in your local repo to get the latest updates. Do not start working before doing `git pull` as this is likely to cause merge conflicts

### Uploading code 
1. To submit code do `git add <filename>`
2. You can add a few more if you like, then `git commit -m "enter some message here about what you're committing"`
3. `git push origin <a particular branch name e.g. **master**>` 

## Branches
Branches are like isolated environments that won't affect code in other environments i.e. code uploaded to a particular branch will not be uploaded to other branches. This is useful if we're trying to implement a feature, and we don't want other people's features to break due to our new code. 

### Creating a branch 
`git checkout -b nameOfBranch`, where the nameOfBranch is typically what you're working on 

### Switching branches 
`git checkout <nameOfBranch>`, where nameOfBranch is which branch you're trying to switch to


## Some things to note: 
1. Please commit your code to your project's branch. **Do not commit to master pls**
2. Once you make a branch, try to code any javascript bits in a separate file, then run the script in html by using <script src = "script.js">, this is important to avoid merge conflicts as much as possible.
3. Please don't `git add` or `git commit` unnecessary code, i.e. if you've created a new javascript file, and tested it in index.html, just commit the javascript file. (It is likely that most people will be testing their code in index.html, if you `git add index.html` it will be a pain during branch merging) 
4. Document your code! Other's may look to your code for examples, please document it well so people know what's going on!
5. Check out the *Projects* page, the button on the left of wiki for a dashboard of tasks we're working on. Please put your name under the task (Click edit -> add your name at the bottom)
# Thanks Everyone!