## First, you need to understand the workflow of this project
![github flow](https://github.com/qpbuilds/qp-project/assets/102274095/b7f641b8-629e-4bc0-85d2-0c4066994025)


## How to grab the project from upstream and clone it to your local machine


On Github:
- Go to the project repository 
- Fork repository 
- Copy HTTPS link from your repo 
- Open the terminal in your local machine and go to the folder you want the file to be with `cd` command


```
# download the file to your computer 
git clone <your HTTPS link> 
```

```
# create and move to a new branch 
git checkout -b <branch name>
```

## How to set up your environment

You'll need to create two files in the `qp-project` folder and add a few variables to set up your local development environment.
- `.env`
  - Add your MongoDB connection string ([instructions on finding the string here](https://www.mongodb.com/docs/manual/reference/connection-string/#find-your-connection-string)) you will also need to add the database name before any queries. See the following environment variable and connection string format `DATABASE_URL=mongodb+srv://<username>:<password>@<cluster>.<mongodb.net ip address>/<database>?<queries if you have them>`
- `.env.local`
  - You'll have to add `NEXT_PUBLIC_API_URI=http://localhost:3000/api` to fetch from the api locally.
  - You'll also have to add `NEXTAUTH_SECRET=<secret you generate>` in order to use next-auth locally. You can generate the secret using the command `openssl rand -base64 32` in your git bash. 

## How to make sure your local repo is up-to-date with the upstream repo

*Please do this before you create a pull request*

```
# Set the upstream link with the HTTPS link of our project repo 
git remote add upstream <original repo URL>   

# Verify the remote setup 
git remote -v   

# To make sure your branch is up-to-date with the upstream repo 
git fetch 
git merge upstream/main

# Create a feature branch
git checkout -b <your feature branch>
```

## Write your code to create a fantastic new feature or fix a bug
**Please commit often.**

## How to commit? Add changes to the staging area first

```
# pick and choose which block of code to add
git add -p .

# OR

# add everything
git add .

# commit your change
git commit -m 'Description of the staged codes'
```

Fetch and Merge with the upstream main again
```
# Push your branch to your own repo
git push origin <your feature branch>
```
## How do I submit a pull request to the upstream repo?

_to be added with image_

## How do I pull in changes to review a Pull Request?

- Ensure your dev branch is up to date by following the directions in [How to make sure your local repo is up-to-date with the upstream repo](https://github.com/qpbuilds/qp-project/wiki/How-do-I-contribute-to-this-project%3F/_edit#how-to-make-sure-your-local-repo-is-up-to-date-with-the-upstream-repo)
- Use the following commands:
```
# Create a new branch locally and go to the branch
git checkout -b <their username>-<their feature branch name> dev

# Pull their changes to your new local branch
git pull https://github.com/<their username>/qp-proje
ct.git <their feature branch-name>
```

- Once their pull request is approved and closed, delete the branch you created
```
# Checkout your dev branch
git checkout dev

# Remove the branch
git branch -D <their username>-<their feature branch name>
```
