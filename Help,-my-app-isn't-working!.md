We often see questions on StackOverflow and MSDN forums that start with that very general question. The best way to figure out what's going on with your app is to isolate the problem to either your mobile client, your backend, or both.

First, we recommend that you either use [Fiddler] to capture traffic to your mobile app (more on that below), or use a simple logging handler in your client to log all outgoing requests. You can then try that request by itself in a REST client like [Fiddler] or [Postman] and see exactly what's happening.

## Log outgoing requests in your mobile client 

### Managed client (Xamarin, Windows)

Here's a [sample HTTP delegating handler](https://github.com/Azure-Samples/app-service-mobile-dotnet-todo-list-files/blob/master/src/client/MobileAppsFilesSample/Helpers/LoggingHandler.cs#L63) that logs all outgoing requests and responses. Use it when you create your `MobileServicesClient` object:

```csharp
client = new MobileServiceClient(YOURURL, new LoggingHandler(true));
```

If you're using offline sync and suspect there is a problem with your local store, use [MobileServiceSQLiteStoreWithLogging](https://github.com/Azure-Samples/app-service-mobile-dotnet-todo-list-files/blob/master/src/client/MobileAppsFilesSample/Helpers/LoggingHandler.cs#L12) instead of the usual `MobileServiceSQLiteStore`.

### iOS native client

To log requests in iOS, use an `MSFilter` to customize the requests sent by the `MSClient` object.

#### Swift example

```swift
class CustomFilter: NSObject, MSFilter {
 
    func handleRequest(request: NSURLRequest, next: MSFilterNextBlock, response: MSFilterResponseBlock) {
        // log the request here
 
        // Invoke next filter
        next(request, response)
    }
}
```
 
Add to your `MSClient` object as follows:
```swift
let client = MSClient(applicationURLString: "https://xxx.azurewebsites.net").clientWithFilter(CustomFilter())
```

#### Objective-C example

Here's a [sample Obj-C LoggingFilter](https://gist.github.com/lindydonna/b2585d0d170dbc6d409ac85bebc03b0c).

To use, add it to your `MSClient` object as follows:

```objc
MSClient *client = [MSClient clientWithApplicationURLString:YOURURL];
LoggingFilter *filter = [[LoggingFilter alloc] init];
client = [client clientWithFilter:filter];
```

### Android client

On Android, use the `withFilter` on the `MobileServiceClient` object:

```java
MobileServiceClient mobileServiceClient = new MobileServiceClient("YOURURL",this).withFilter(
    new ServiceFilter() {
        @Override
        public ListenableFuture<ServiceFilterResponse> handleRequest(ServiceFilterRequest request, NextServiceFilterCallback nextServiceFilter) {
            // Get the request contents
            String url = request.getUrl();
            String content = request.getContent();

            if (url != null) {
                Log.d("Request URL:", url);
            }

            if (content != null) {
                Log.d("Request Content:", content);
            }

            // Execute the next service filter in the chain
            ListenableFuture<ServiceFilterResponse> responseFuture = nextServiceFilter.onNext(request);

            Futures.addCallback(responseFuture, new FutureCallback<ServiceFilterResponse>() {
                @Override
                public void onFailure(Throwable exception) {
                    Log.d("Exception:", exception.getMessage());
                }

                @Override
                public void onSuccess(ServiceFilterResponse response) {
                    if (response != null && response.getContent() != null) {
                        Log.d("Response Content:", response.getContent());
                    }
                }
            });

            return responseFuture;
        }
    }
);
```

### JavaScript & Apache Cordova client

The JavaScript client (and hence the Apache Cordova implementation) also uses a filter, which is just a function that the request gets passed through.

```javascript
function filter(request, next, callback) {
    // Do any pre-request requirements here
    console.log('request = ', request);                     // Example: Logging
    request.headers['X-Custom-Header'] = "Header Value";    // Example: Adding a custom header
     
    next(request, callback);
}
```
 
Your client initialization looks like this:
```javascript
var client = new WindowsAzure.MobileServiceClient("https://xxx.azurewebsites.net").withFilter(filter);
```

## The server database is not created (.NET Server SDK with Entity Framework)

The .NET Server SDK uses Entity Framework Code First with a database initializer that creates the database if it doesn't exist. By default, Code First creates the database (and seeds it with the optional `Seed` method) when the database is first accessed. So, just deploying a server project will not create the database for you--you have to first send a request. You can do this by either using a quickstart client app or by using a REST client (see below).

To learn more, see:
- [Entity Framework “Code First” not seeding or creating databases - no errors](http://stackoverflow.com/questions/7016049/entity-framework-code-first-not-seeding-or-creating-databases-no-errors)
- [Why is the seed method not being called?](http://stackoverflow.com/questions/30318357/why-is-the-seed-method-not-being-called)
- [Database.Initialize Method](https://msdn.microsoft.com/en-us/library/system.data.entity.database.initialize(v=vs.103).aspx)

## Exceptions in the debugger

You should also enable breaking on exceptions in your client app. If you're using Visual Studio, turn on the exception assistant in **Tools** -> **Options** -> **Debugging** -> **General** -> **Enable the exception assistant**. You may also want to turn on first-chance exceptions in the Exceptions debug window (press Ctrl+Alt+E while debugging), or put a breakpoint on the line(s) of code that are causing errors.

## Using a REST client to test your service

Once you know what requests are being sent from your client, you can debug the request itself using a REST client such as [Fiddler] or [Postman].

On Azure Mobile Apps, there's now a required header that specifies that you're using a Mobile Apps client. (See [Client and server versioning in Mobile Apps and Mobile Services](https://azure.microsoft.com/en-us/documentation/articles/app-service-mobile-client-and-server-versioning/) for more details.) Just add the header `ZUMO-API-VERSION` with a value of `2.0.0` in your request.

For instance, to see all items in the default Todo table that is in the Mobile Apps quickstart, you would do:

```
GET https://service.azurewebsites.net/tables/TodoItem
HEADERS: ZUMO-API-VERSION: 2.0.0 
```

If you get a 500 error, then you know the problem is in your backend code. The next step is to look at server side logs and/or debug your service. 

If you are using authentication, you can use the same authentication token that your mobile client sent. Look for the header `X-ZUMO-AUTH` and use the same header and value in your REST client request.

## Server-side logging 

By default, IIS hides full error details for ASP.NET sites. To turn on logs in the response, including the stack trace, add the following to your Web.config:

```xml
<configuration>
  <system.web>
    <customErrors mode="Off" />
  </system.web>

  <system.webServer>
    <httpErrors errorMode="Detailed" />
  </system.webServer>
</configuration> 
```

You should also add the following in your Startup configuration:

    config.IncludeErrorDetailPolicy = IncludeErrorDetailPolicy.Always

To see streaming logs as you have failed requests, turn on streaming logs for your mobile backend. In the Azure portal, go to **Settings** -> **Diagnostic Logs** and turn on **Application Logging (Filesystem)**. Note that this setting turns itself off after 12 hours to minimize the effect on site performance. 

To view the logs, go to **Tools** -> **Log Stream**. Alternatively, you can go to your Kudu site from **Tools** -> **Kudu**. Kudu will also show you detailed information about your site, such as environment variables and running processes.

To learn more about logging options, see [Enable diagnostics logging for web apps in Azure App Service](https://azure.microsoft.com/en-us/documentation/articles/web-sites-enable-diagnostic-log/).

## Remote debugging (.NET server SDK)

If logging doesn't help isolate the source of the problem, you can attach a debugger to your service. This is not recommended for production services, since it has a big impact on site performance.

First, try reproducing the problem when running the service locally in IIS Express. Make sure your connection strings in your web.config match what you have in the Azure portal. If you are running your mobile client on a different machine than your IIS Express instance, see instructions below on how to use Fiddler to open up your service on your network.  

If the problem doesn't reproduce locally, you can remote debug your service. First, redeploy your site using a Debug build, so that the symbols are present. Then, in Visual Studio right-click on your site in Cloud Explorer or Server Explorer, and select **Attach Debugger**. When you have finished debugging, use the debugger stop button to detach the debugger. For more on remote debugging, see [Troubleshoot an app in Azure App Service using Visual Studio](https://azure.microsoft.com/en-us/documentation/articles/web-sites-dotnet-troubleshoot-visual-studio/). 

## Remote debugging (Node.JS)

Check out this great blog post: [Debug Node.JS Azure Mobile Apps with Node Inspector](https://blogs.msdn.microsoft.com/waws/2016/04/07/debug-node-js-azure-mobile-apps-with-node-inspector/).

## Using Fiddler to serve requests from your local Windows box

If you're using an iOS simulator, you can't run your server on the same machine as your mobile client. By default, IIS Express does not open ports that can be accessed by other machines, but you can use Fiddler to allow these requests.

For an iOS simulator, follow the guide [Configure Fiddler for Mac](http://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/ConfigureForMac), since the simulator inherits network settings from the host Mac. If you're using an iOS device, see [Capture Traffic from iOS Device](http://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/ConfigureForiOS). For Android, see [Configure Fiddler for Android](http://docs.telerik.com/fiddler/Configure-Fiddler/Tasks/ConfigureForAndroid).

## If all else fails

If none of the above steps help you track down the problem, feel free to ask for help!  Post a question on either [StackOverflow](http://stackoverflow.com/questions/tagged/azure-mobile-services) or [MSDN Forums](https://social.msdn.microsoft.com/forums/azure/en-US/home?forum=azuremobile) and a member of the product team will answer it within a few days.
<!-- URLs -->

[Fiddler]: http://www.telerik.com/fiddler
[Postman]: https://www.getpostman.com/