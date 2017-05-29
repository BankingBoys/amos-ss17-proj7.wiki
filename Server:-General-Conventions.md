# Server: General Conventions

* All endpoints can be found in package "api"
* Each domain logic gets extra package, like "auth" for all authentification / authorization logic and "banking" for all the logic concerning the banking, like adressing Adorsys API
* in package "persistence" the transactions are done via JPA using Repository pattern
* package model contains model classes that are not required by the client (-> those are in project dtos)

## Package "persistence"

The persistence package contains a class EntityManagerFactoryProvider that provides all the repository classes with a configured entity manager (-> password for db out of environment variable VIRTUAL_LEDGER_DB_PASSWORD)

The repository classes can be injected where required and perform transactions with database. In failures a rollback is usually performed.

## Package "api"

Here Endpoints are specified. Read [here](/BankingBoys/amos-ss17-proj7/wiki/Server:-REST-Interface) about our REST interface.

## Package "banking"

Read [here](/BankingBoys/amos-ss17-proj7/wiki/Server:-Adorsys-Banking-API) more about the banking package and the communication with adorsys api.