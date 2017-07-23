# Server: General Conventions

* All endpoints can be found in package "api"
* Each domain logic gets extra package, like "auth" for all authentification / authorization logic and "banking" for all the logic concerning the banking, like adressing Adorsys API
* in package "persistence" the transactions are done via JPA using Repository pattern
* package model contains model classes that are not required by the client (-> those are in project dtos)

## Package "persistence"

Spring Repository pattern is used to perform queries on the database. The configuration of the database connection is stored in the "ressources/application.properties" file. In the current configuration the password of the database is read from the environment variable "VIRTUAL_LEDGER_DB_PASSWORD", so that we do not need to check it in into GitHub.

The model classes with the JAP / Hibernate annotation can be found in the package "model".

## Package "api"

Here Endpoints are specified. Read [here](/BankingBoys/amos-ss17-proj7/wiki/Server:-REST-Interface) about our REST interface.

## Package "banking"

Read [here](/BankingBoys/amos-ss17-proj7/wiki/Server:-Adorsys-Banking-API) more about the banking package and the communication with adorsys api.

## Package "contacts" / "savings"

In these packages are the logic operations stored that are required to manage SavingAccounts and Contacts.