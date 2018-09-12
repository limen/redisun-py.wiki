Welcome to the redisun-py wiki!

This project aims to make Redis munipulations easy, by using lua scripts to encapsulate Redis commands together.

Most of the lua scripts could deal with multiple keys.

First we need to make sure what the lua scripts should do **before** they manipulate keys.

+ Before calling a command that only support a certain data type, the script shoud check the key's type first. The command would execute only if the type is compatible with the command.

Then we need to make sure what the lua scripts should return

+ the key to manipulate
+ a code that indicates manipulation status (likes http status code), such as ok or error happened
+ the return value of the command if it is compatible with the key's type   

At last, we need to make sure what the Python client should do

+ decode bytes to string (optional, default yes)
+ decode hash in format of list to dict (optional, default yes)
+ decode zset in format of list to dict (optional, default yes)
+ transform integer string returned by TTL, ZRANK to integer 
+ transform float string returned by ZSCORE to float 

### Manipulation status codes

+ 0 - Everything is OK
+ 1 - Command not compatible with key's type
+ 2 - Redis server error 
+ 3 - Existance not satisfied