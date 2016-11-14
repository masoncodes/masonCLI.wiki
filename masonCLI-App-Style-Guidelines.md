## While this isn't required, its good if you want to make an app

All command prompts start with `>`

All input prompts start with `>>`

Numerical input should be `n(x) = ` unless it has a name, like 'index'

Adding code to masonCLI should look like this:

```
elif command == 'yourapp':
    apps.yourapp()
```

Selection between multiple options should look like this:

```
Option (1), Option (2), or Option (3)?
>> 2
You have selected Option 2.
```

DO NOT place your app code under the `else` statement in masonCLI.py. This *WILL* break masonCLI.