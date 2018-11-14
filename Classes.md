## Admin 
Is this class necessary?

## User
_Attributes:_
* Id
* Username
* Email
* Password
* First Name
* Last Name
* Created at
* Updated at

_Operations:_
* Login
* Register
* Change information

## Transaction

_Attributes:_
* Id
* Amount (int)
* Monthly (boolean)
* UserId (foreign key)
* Created at
* Updated at

_Operations:_
* Add
* Remove
* Change

## Income
Inherits from "[Transaction](https://github.com/felixwetell/simple-finance/wiki/Classes#transaction)"

_Attributes:_

_Operations:_

## Expense
Inherits from "[Transaction](https://github.com/felixwetell/simple-finance/wiki/Classes#transaction)"

_Attributes:_

_Operations:_