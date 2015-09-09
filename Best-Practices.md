# Best practices

These are tips to help you get the most out of Aye Aye. They are somewhat subjective, and likely to change over time
to reflect new ways of using Aye Aye that the developers hadn't considered.

  1. Serialize
  2. Deserialize
  3. Generators
  4. Helpers
  
## Serialize

Aye Aye provides an interface called `\AyeAye\Formatter\Serialize` that can be implemented on Classes you plan or
returning from endpoints. This helps you control what properties can will be returned by returning an array.
 
##### Example

```php
use \AyeAye\Formatter\Serializable;

class User implements Serializable
{
    protected $username;
    
    protected $passwordHash;
    
    public function ayeAyeSerialize()
    {
        return [
            'username' => $username,
        ];
    }
}
```

In this example, `$username` which we're ok returning to unknown consumers is given, but `$passwordHash` is not. It's
important to note that serializing is done recursively. This prevents you from accidentally leaking `$passwordHash` by
making `User` a property of another object that gets returned. However, this does make large, deep objects slower to
format, and can error out if it's caught in a recursion.
