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

## Deserialize

Similar to telling Aye Aye how to serialise your data, you can also tell it how to deserialize it. Imagine you want to
get a whole lot of data about a `User` or other object from a consumer. You could ask for each parameter individually,
or you could ask for a user object, and implement the Deserializable interface.

```php
use \AyeAye\Formatter\Deserializable;

class User implements Deserializable
{
    protected $username;
    
    protected $passwordHash;
    
    public function getUsername()
    {
        return $username;
    }
    
    public static function ayeAyeDeserialize(array $data = [])
    {
        $user = new static();
        if(array_key_exists('username', $data)) {
            $user->username = $data['username'];
        }
        return $user;
    }
}
```

Now you can tell the user to send you a user object instead:

```php
public function postUserEndpoint(User $user)
{
    return $user->getUsername();
}
```

Which will work if there is a user array or user object in the request:

```json
{
    "user" : {
        "username" : "Alice"
    }
}
```
