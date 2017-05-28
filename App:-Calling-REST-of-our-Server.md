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

MockedXProvider contains a dummy implementation that can be used for offline walkthroughs (not with complete functinality).

HttpXProvider handles the real implementation. A typical implementation for calling one REST endpoint and then informing the observer looks like this:

```
final retrofit2.Call<List<BankAccess>> responseMessage = retrofit.create(Restapi.class).getBankAccess(authenticationProvider.getToken());

// Here happens the magic of Retrofit where a ready to sent request is
// created out of the Restapi class (which is an interface by the way).

final PublishSubject observable = PublishSubject.create();

// Like this an observable is created which will be returned before the server sends a response.

responseMessage.enqueue(new Callback<List<BankAccess>>() {

// This sends the asynchronous request

    @Override

    public void onResponse(retrofit2.Call<List<BankAccess>> call, Response<List<BankAccess>> response) {

    // called if response came through

        if (response.isSuccessful()) {

            // status code 200

            List<BankAccess> bankAccesses = response.body();

            Log.v(TAG, "Fetching of bank accesses was successful " + response.code());

            observable.onNext(bankAccesses);

            // observable notifies observer and passes object

        } else {

            Log.e(TAG, "Fetchin of bank accesses was not successful! ERROR " + response.code());

            observable.onError(new Throwable("Fetching of bank accesses was not successful!"));

            // observable notifies observer that something didn't work

        }

    }

    @Override
    public void onFailure(retrofit2.Call<List<BankAccess>> call, Throwable t) {

        // called if no connection could be set up

        Log.e(TAG, "No connection to server!");

        observable.onError(new Throwable("No connection to server!"));

        // observable notifies observer that something didn't work

    }

});

// return observable (code that implements Callback happens after this)
return observable;
```

## Calling the method

Calling the method that responses an observable should look like this:

```
authenticationProvider.login(userID, password)

                                .subscribeOn(Schedulers.newThread())

                                .observeOn(AndroidSchedulers.mainThread())

                   // those two line ensure that the observing doen't happen

                   // on the main thread, so UI is not blocked

                                .subscribe(new Observer<String>() {

                                    @Override
                                    public void onSubscribe(@NonNull Disposable d) {

                                    }

                                    @Override
                                    public void onNext(@NonNull String s) {
                                        // do logic here if successful
                                    }

                                    @Override
                                    public void onError(@NonNull Throwable e) {
                                        // do logic here if error happened
                                    }

                                    @Override
                                    public void onComplete() {

                                    }
                                });
```