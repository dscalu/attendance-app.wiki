## Learning Objectives
 - Understand how to use Angular CLI to generate a new project.
 - Understand the basic dependencies required to run a new angular project
 - Understand the use of npm in angular

## Step 0: Setting up your local development environment

Install nodejs: https://nodejs.org/en/
Install Intellij Ultimate: https://www.jetbrains.com/idea/download/#section=linux

NB: Ensure to install ultimate and request for student license.
https://www.jetbrains.com/student/

### Confirm installation
Open your terminal and execute the following commands
`node --version`
`npm --version`

## Step 1: Install the Angular CLI
The Angular CLI is a program used to create new angular projects, generate *schematics* and library code, and perform a variety of ongoing development tasks such as serving the project, testing, bundling, and deployment.

Install the Angular CLI globally using npm, open a terminal/console window and enter the following command:

`npm install -g @angular/cli`

## Step 2: Create an angular web application

To create a new workspace and initial app project:

Run the CLI command ng new and provide the name attendanceapp, as shown here:

`ng new my-app`

NB: the ng command here represents the angular cli.
> select y for routing and scss for style

ng installs the necessary Angular npm packages and other dependencies.

It also creates the following workspace and starter project files:

A new workspace, with a root folder named attendanceapp
An initial skeleton app project, also called *app* (in the src subfolder)
An end-to-end test project (in the e2e subfolder)

Related configuration files
The initial app project contains a simple Welcome app, ready to run.

## Step 3: Serve the application
Angular includes a server so that you can easily build and serve your app locally.

Go to the workspace folder attendanceapp.

Launch the server by using the CLI command ng serve, with the --open option.

cd attendanceapp
ng serve --open
The ng serve command launches the server watches your files, and rebuilds the app as you make changes to those files.

The --open (or just -o) option automatically opens your browser to http://localhost:4200/.