
## Learning Objectives
 - Understand how to create components and services

## Step 1 creating a folder structure for the project
attendanceapp > src

     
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