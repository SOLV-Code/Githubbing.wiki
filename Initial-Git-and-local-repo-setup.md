*Contributed by [@MMKindree](https://github.com/MMKindree])*


## Step 1: Get Github Account

Create an account at www.github.com


## Step 2: Download Git

Install git from here: https://git-scm.com/downloads


## Step 3: Generate Personal Access Token

To generate the "Personal Access Token" for the local setup, you need to:
- click on you3r user icon in the top right
- select "Settings"
- scroll down the menu on left to "Developer Settings" and click it
- then click "Personal Access Tokens"
- then click "Generate Token"
- Need to enter a note, such as "FirstToken" or "ThisProject"
- Select: "no expiration", and click on "repo" for the scope.
- Token is generated, copy that elsewhere

## Step 4: Get local copy of the repo
- in the repo you want, click on the green "CODE" button and copy the URL
-Navigate to folder on your desktop where you want the cloned directory
-Right click and select "Git Bash Here"
-Enter in the command line:
```
> git clone {COPY URL} (This requires Shift+Ins for Git Bash)
```
-Window pops up, either enter username and  password or token
-Select "Token" and copy-paste token generated in Step 3


