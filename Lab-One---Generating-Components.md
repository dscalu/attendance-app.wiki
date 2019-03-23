
## Learning Objectives
 - Understand how to create components and services

## Step 1 creating a folder structure for the project
     
     |-- src 
         |-- app
     
             |-- components 
                 |-- login
                 |-- homepage
                 |-- not-found
     
             |-- services 
                 |-- authentication
                 |-- guards
                 |-- http
     
             |-- shared
                 |-- libraries
                     |-- customLibraries1
                 |-- header
                 |-- footer
                 |-- nav-bar
                 |-- models

    |-- assets
        |-- images
        |-- js
        |-- libraries

## Step 2 Generating components 
### Create a directory called components, services, shared
```
cd components
```
```
ng generate component login
```
```
ng generate component homepage
```
```
ng generate component notFound
```

## Step 3 Remove boilerplate code
Sidenote: In computer programming, boilerplate code refers to sections of code that have to be included in many places with little or no alteration. 

Remove the template code in the app.component.html
Add this line of code
```
<router-outlet></router-outlet>
```