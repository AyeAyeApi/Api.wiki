# Core Documentation

> Incomplete

1. [Controllers](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#controllers)
2. [Self Documentation](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#self-documentation)
3. [Formatters](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#formatters)
4. [Exceptions](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#exceptions)

## Controllers

Controllers serve two functions.
 
  1. To provide endpoints. These are 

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