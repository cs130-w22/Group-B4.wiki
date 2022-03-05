# Installation Process (on local machine):
First, you should have a .env file in the /flannel directory containing the database password (DATABASE_PWD=xxx), salt_hash (SALT_HASH=xxx), and prod flag (PROD=0/1)
In one terminal, run **npm run local-start** (must be in the /flannel directory) to run the node app on your localhost.
In another terminal, run **node start.js** (must be in the /flannel directory) to run the node server to communicate with backend.
Some installations you may have run in your environment:
* npm install --save-dev react-dev-utils
* npm install @mui/material @emotion/react @emotion/styled
* npm install express
* npm install --save-dev jest
* npm install react-cookie
* npm install react react-dom
* Note that these are just a couple examples of the needed installations. To see a full list of our project's dependencies and their respective versions, check out the package.json file: https://github.com/cs130-w22/Group-B4/blob/main/flannel/package.json

# Deployment Process
To deploy our application, we utilized the free tier of Heroku. Heroku is a PaaS that allows users to select popular web stacks (such as NodeJs, Ruby, etc.) and have pre-defined server environments setup for these stacks and their respective architectures. 

For our deployment, we utilized Heroku's existing environment setup for NodeJs and were able to deploy to Node directly from our main branch. Through adding our Heroku project as an additional remote 'heroku' in addition to our normal github remote 'origin', we were able to selectively push our builds to Heroku.

To push a build to heroku, after committing our changes to the git tree structure, we would run the following command in our CLI:
```
$ git subtree push --prefix flannel heroku main
```
We utilized the "subtree ... --prefix flannel" tool of git due to expectations of the Heroku build environment. Since Heroku's NodeJs environment expects an NPM project structure with a package.json file at the root of the directory, our github repo did not meet the standard expectations since our NPM project is within the subdirectory flannel. Therefore, when we push our project to Heroku, we have to specify that we wish to push the files in the flannel directory specifically. 

After pushing to Heroku, Heroku automatically kicks off a new build, running "npm install" and then our "build" and "start" scripts that are specified in package.json. After finishing these setup commands, our Express server, which serves both our frontend files as well as our backend business logic, is up and running on https://flannel-ucla.herokuapp.com/.
