# Adorsys Banking API

We are using the API from Adorsys to access the data of bank institutes. Therefore we built the package "banking" with serveral funcionalities.

## Important components:

### Package model
Here all required model classes can be found that are required to call and receive results from BankingApiFacade.

### BankingApiFacade
This class should be injected into other classes in order to communicate with the banking api.

### BankingApiDummy (Annotation)
All the dummy classes are annotated with this to distinguish between real implementation and dummy implementation.

### BankingApiConfiguration
All required configuration data can be found here. Starting with the URL for adressing the adorsys api, ending with dummy configurations.

### BankingApiBinder
This class is used by the BankingApiFacade to load dynamically real implementation or dummy by using the BankApiConfiguration.

### xEndpoint
This is the interface declaration which the real implementation and the dummy have to implement.

### DummyXEndpoint
For testing and making adorsys independent runs without complete functionality these dummies are used (annotated with @BankingApiDummy).

### HttpXEndpoint
These classes handle the real communication with adorsys api.

### Package adorsys.api.json
These classes are required to parse the responses from Adorsys (Json HAL format) into usable model objects.

