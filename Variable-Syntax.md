### Basics

Note: Variables names and values cannot contain a `,` or `;`. You will NOT get a warning if your names/values contain these characters  
Variables are stored locally per player. There is currently not a way to sync variables between players

Basic variable syntax goes `varName,varValue`. Each pair is separated by a `,` (comma).

### Var stacking
You can set/check multiple variables at once by adding a `;` (semicolon) between them.  
`var1,val1;var2,val2;var3,val3`  
When checking vars like this it treats it as an `and` comparitor, so all checks must return true for the whole check to be true.

### Misc
You can check against a variable that does not exist. If a var does not exist, it will always return false.