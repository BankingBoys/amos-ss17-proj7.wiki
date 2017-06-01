# Adorsys Banking API

We are using the API from Adorsys to access the data of bank institutes. Therefore we built the package "banking" with serveral funcionalities.

Note, that when the user "test@user.de" is used, we do NOT adress the adorsys api. We use dummy data instead to provide full functionality, which gets deleted after restarting the server

## Important components:

* Package **model**:
Here all required model classes can be found that are required to call and receive results from BankingApiFacade.

* **BankingApiFacade**:
This class should be injected into other classes in order to communicate with the banking api.

* **BankingApiDummy** (Annotation):
All the dummy classes are annotated with this to distinguish between real implementation and dummy implementation.

* **BankingApiConfiguration**:
All required configuration data can be found here. Starting with the URL for adressing the adorsys api, ending with dummy configurations.

* **BankingApiBinder**:
This class is used by the BankingApiFacade to load dynamically real implementation or dummy by comparing the username with the one stored in BankApiConfiguration.

* **xEndpoint**:
This is the interface declaration which the real implementation and the dummy have to implement.

* **DummyXEndpoint**:
For testing and making adorsys independent runs without complete functionality these dummies are used (annotated with @BankingApiDummy).

* **HttpXEndpoint**:
These classes handle the real communication with adorsys api.

* **Package adorsys.api.json**:
These classes are required to parse the responses from Adorsys (Json HAL format) into usable model objects.


## Instructions to add a new endpoint

1. create a new folder for your endpoint in banking.adorsys.api
2. create an interface for your XEndpoint with the method declarations
3. create a dummy class DummyXEndpoint and implement the methods of the interface; don't forget to annotate with @BankingApiDummy and @RequestScoped
4. create a real implementation HttpXEndpoint with calling the real api (implements also the interface, @RequestScoped @Default); 
banking.adorsys.api.json is the right place to add classes that are required to extract data from response (Json HAL format)
5. add an attribute to BankingApiConfiguration wether the dummy or the real implementation should be used (generate getter as well)
6. create a new members in BankingApiBinder for dummy and implementation and inject via constructor (for this inject dummy with @BankingApiDummy and implementation with @Default; dont forget @Inject over setter); generate a getter for the new member, returned object based on given username.
7. create a method in BankingApiFacade to call the dummy/http implementation
provided by BankingApiBinder
8. use the BankingApiFacade in the right place