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
<...>
