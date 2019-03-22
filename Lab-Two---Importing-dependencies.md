## Overview
We will look at two major ways to add common javascript libraries to an angular project

## Learning Objectives  
 - Understand how to add and use dependencies in a project

Dependencies are organised two 
The Angular Framework, Angular CLI, and components used by Angular applications are packaged as npm packages and distributed via the npm registry.

You can download and install these npm packages by using the npm CLI client, which is installed with and runs as a Node.js® application. By default, the Angular CLI uses the npm client.

The package.json is organized into two groups of packages:

Dependencies are essential to running applications.
DevDependencies are only necessary to develop applications.

## Adding a bootstrap framework to your project.
Option 1: Installing bootstrap and jquery via npm and add adding scripts and styles to angular.json.

Option 2: Importing bootstrap style and script files in src/index.html. You can use a bootstrap CDN.
as demonstrated here https://getbootstrap.com/docs/4.0/getting-started/introduction/#quick-start

Option 3: Installing bootstrap via npm and importing 
@import "~bootstrap/dist/css/bootstrap.css"; in src/styles.css.

Option 3: Installing and using ng-bootstrap 

`npm install --save @ng-bootstrap/ng-bootstrap`
NB: It's a library that contains native Angular components for Bootstrap’s markup and CSS styles. It's not dependent on jQuery or Bootstrap’s JavaScript.

We will go with option 1 for this app
`npm install bootstrap jquery popper`

This will install bootstrap jquery and popper in your local project's node_modules
add ` "node_modules/bootstrap/dist/css/bootstrap.min.css"` to you angular.json > projects > attendanceapp > architect > build > styles

add the javascript libraries to angular.json > projects > attendanceapp > architect > build > scripts
`  "node_modules/jquery/dist/jquery.slim.min.js",
  "node_modules/popper.js/dist/umd/popper.min.js"
  "node_modules/bootstrap/dist/js/bootstrap.min.js"`

Make sure the popper comes before bootstrap