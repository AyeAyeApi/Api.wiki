# Core Documentation

> Incomplete

1. [Controllers](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#controllers)
2. [Self Documentation](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#self-documentation)
3. [Formatters](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#formatters)
4. [Exceptions](https://github.com/AyeAyeApi/Api/wiki/Core-Documentation#exceptions)

## Exceptions

Aye Aye includes a special Exception designed to provide more useful information to your end users. Simply, they can be given two messages, one for you and your logs, and one to send the user. Furthermore, the status of the exception will be carried forward as an HTTP status. Let's have a look at the constructor:

```php
public function __construct($publicMessage = '', $code = 500, $systemMessage = '', \Exception $previous = null)
```

The important thing to note here is that the first message is now public. This message can be used to inform the user of what went wrong. The code defaults to 500, which will be translated to an Internal Server Error.