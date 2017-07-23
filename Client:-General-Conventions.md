# General Conventions
- the packages are structured logically and view based
- the package name is always lowercase
- the naming of layouts is structured as:
  1. Component name
  2. Android specific class (activity, list, etc.)
- string (which are defined at main/res/) conventions are:
  1. Component name
  2. Associated view 
  3. View specific term (e.g. text, title, hint, etc.)

## Package "api"
- contains the communication with the server
- structured in "auth" for login and register and "banking" for bank accesses and accounts

## Package "api.auth"
- encapsulates the logic of login and register

## Package "config"
- encapsulates configuration logic of the app

## Package "dagger"
- encapsulates the dependency injection framework dagger

## Package "data"
- holds the classes that do the management of the data received from the server

## Package "localStorage"
- encapsulates the logic for accesing the local SqlLite DB

## Package "views"
- holds the view elements with the corresponding logic
