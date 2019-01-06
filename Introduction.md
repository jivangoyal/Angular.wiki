### 1. Create a project folder

### 2. In VS Code, go to

`View -> Terminal or Alt+F12`

### 3. In the terminal, create a new workspace (installs the necessary Angular npm packages and other dependencies) 

`ng new angular-tour-of-heroes`

It creates the following workspace and starter project files:
* A new workspace, with a root folder named angular-tour-of-heroes.
* An initial skeleton app project, also called angular-tour-of-heroes (in the src subfolder).
* An end-to-end test project (in the e2e subfolder).
* Related configuration files.

### 4. Serve the application

`cd angular-tour-of-heroes`
`ng serve --open`

### 5. navigate to the src/app, 

* in _app.component.ts_ change title
* in _app.component.html_ change template e.g. replace contents with `<h1>{{title}}</h1>`
* in _style.css_ change code to 

***
<script src="https://gist.github.com/jivangoyal/867865762bf9a9bc48e4aa030883cd15.js"></script>
***



