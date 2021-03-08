# Managing RWA with Atom

1. Open Atom
2. Go to File>open folder
3. Select your folder cypress-realworld-app
4. click on select folder

## Start the app on Atom

1. First, we will install a terminal/command line we can use directly in Atom. Inside of Atom. (going to the menu option file > setting)

2. In the settings, click on the install tab, search for “platformio-ide-terminal” in the search bar, and hit `Install`

3. Open up the terminal by going to the menu option `Packages > platformio-ide-terminal > Toggle`

4. On your project folder (i.e. C:\Documents\CypressProject\cypress-realworld-app>) introduce 

`yarn start`

3. The app should start on the browser on `http://localhost:3000/`

## Start testing with Cypress

1. Open a second terminal (Split terminal - go to terminal>split terminal)
2. on the same location (project folder cypress-realworld-app) introduce

`yarn cypress:open`