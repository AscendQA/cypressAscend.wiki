Welcome to the cypressAscend wiki!

# Setup for cypress and real world application [RWA](https://www.cypress.io/blog/2020/06/11/introducing-the-cypress-real-world-app/)

## Prerequisites:
1. Downloading and installing Node.js, NPM & Yarn

[Download Node.JS](https://nodejs.org/es/download/)

[Download NPM](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
`npm install -g npm`

[Download Yarn](https://yarnpkg.com/getting-started/install)
`npm install -g yarn`

2. [Checking your version of npm and Node.js](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm#checking-your-version-of-npm-and-nodejs)

`node -v`

`npm -v`

[Checking your version of Yarn](https://yarnpkg.com/getting-started/install#about-global-installs)

`yarn --version`

## Get started with the RWA:

1. On your terminal (CMD), make a new folder on your preference location (i.e. C:\Documents\CypressProject)

`C:\> cd Documents`

`C:\Documents> mkdir CypressProject`

`C:\Documents> cd cypressproject`

2. Clone the repository from github:

`C:\Documents\CypressProject> git clone https://github.com/cypress-io/cypress-realworld-app.git`

3. For the following commands you need to enter to the new folder that was crated / Cloned

`C:\Documents\CypressProject> cd cypress-realworld-app`

4. Install all the dependencies of the project

`C:\Documents\CypressProject\cypress-realworld-app> yarn install`

5. Start the app on a localhost 3000 Note: leave this terminal open

`C:\Documents\CypressProject\cypress-realworld-app> yarn start`

6. open a new terminal (CDM) to Start testing with cypress.

`C:\> cd Documents\CypressProject\cypress-realworld-app`

`C:\Documents\CypressProject\cypress-realworld-app> yarn cypress:open`

7. Open your project folder on your IDE of preference to edit any part of the project.

## Managing RWA with Visual Studio Code

1. Open VS
2. Go to File>open folder
3. Select your folder cypress-realworld-app
4. click on select folder

### Start the app on VSC

1. Open the terminal (go to terminal>new terminal)
2. On your project folder (i.e. C:\Documents\CypressProject\cypress-realworld-app>) introduce 

`yarn start`

3. The app should start on the browser on `http://localhost:3000/`

### Start testing with Cypress

1. Open a second terminal (Split terminal - go to terminal>split terminal)
2. on the same location (project folder cypress-realworld-app) introduce

`yarn cypress:open`


