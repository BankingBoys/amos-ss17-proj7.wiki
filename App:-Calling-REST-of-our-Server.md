# App: Calling REST of our Server

Everything we need to adress our REST interface lies in the api package.
As dependencies for adressing the REST interface Retrofit v2.0.2, Okhttp v3.2.0, and Gson v2.7 are used. For dealing with asynchronity, we decided to use Observables from RxAndroid v2.0.1 and RxJava 2.1.0

## Restapi
In this class all endpoints of the server are listed and annotated.
Example:

```
@POST("/api/banking")

Call<Void> addBankAccess(@Header("Authorization") String token, @Body BankAccessCredential bankAccessCredential);
```

Above th method declaration, an annotation (@GET, @POST, @PUT, @DELETE) specifies the REST call type and in brackets the relative URL.
The Method itself returns a Call<T> with T as response class. Parameters can be passed to specific parts of the Http Request. Here @Header("Authorization") puts the token into a header field Authorization. @Body specifies that this model class will be sent in the Request body.

## Package X
In the packages in api, there are always the files. A XProvider as an interface that specifies all the methods that the provider should be capable of (normally one per REST endpoint). All the methods return Obersables for handling asynchronity elsewhere than in the provider classes.
