# Core Documentation

> Incomplete

1. [Controllers](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#controllers)
2. [Self Documentation](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#self-documentation)
3. [Formatters](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#formatters)
4. [Exceptions](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#exceptions)

## Controllers

Controllers serve two functions.
 
  1. To provide endpoints.
  2. To route to other controllers.
  
### Endpoints

Endpoints are the bread an butter of an api, they provide the functionality. In Aye Aye, endpoints are specially named
methods inside controllers. The naming convention works like this `[verb][Name]Endpoint`.

  1. The `[verb]` is an HTTP verb or method. For example `get` and `post` are valid verbs. These are written in lower 
     case.
  2. The `[Name]` is the name of your endpoint as it will appear in the url. The is must start with a capital letter
     and if the endpoint is multiple words that you'd like to separate, then each new word should be capitalised.
  3. The word `Endpoint` is added to the end to tell Aye Aye that this is an endpoint, and not some other type of
     method, you do not want visible and accessible to the outside world.

> Example

```php
public function getHelloWorldEndpoint(...) {
   ...
}
```

In the example above, we have created an endpoint called HelloWorld. It uses the `get` verb, so you can access it by
sending a `get` request to `/hello-world`. Notice the casing of the name caused the url to break into a readable

## Exceptions

Aye Aye includes a special Exception designed to provide more useful information to your end users. Simply, they 
can be given two messages, one for you and your logs, and one to send the user. Furthermore, the status of the 
exception will be carried forward as an HTTP status. Let's have a look at the constructor:

```php
public function __construct($publicMessage = '', $code = 500, $systemMessage = '', \Exception $previous = null)
```

The important thing to note here is that the first message is now public. This message can be used to inform the 
user of what went wrong. The code defaults to 500, which will be translated to an Internal Server Error.

#### Examples

```php
class ExceptionController extends Controller
{
    /**
     * @throws Exception
     */
    public function getNotFoundEndpoint()
    {
        throw new Exception(
            'Sorry, I couldn't find that thing',             // The message sent to the user
            404,                                             // The status code to send
            'User was looking for a thing that didn't exist' // Message for logs, not seen by the user
        );
}
```