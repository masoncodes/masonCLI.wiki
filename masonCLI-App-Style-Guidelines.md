## While this isn't required, its good if you want to make an app

All command prompts start with `>`

All input prompts start with `>>`

Numerical input should be `n(x) = ` unless it has a name, like 'index'

Adding code to masonCLI should look like this:

`    elif command == 'yourapp':`

`        apps.yourapp()`

DO NOT place your app code under the `else` statement in masonCLI.py. This *WILL* break masonCLI.