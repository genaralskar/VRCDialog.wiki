Dialog is written in a basic form of Yarn script, the language use by YarnSpinner. NOT all YarnSpinner features are supported! But there should still be enough to be useful. You can learn more about Yarn script here: https://docs.yarnspinner.dev/beginners-guide/syntax-basics  
Again, NOT all features are supported, check below to see what is!

## Supported Features
### Nodes
Basic Node Syntax:
```
title: NodeTitle
---
Name: This is a line of dialog!
Name: Here's one with an {variableName} inline variable!
Without a name, it appears in front of you!
-> This is an option!
    <<jump thisIsAnOptionNode>>
-> This is an option that may be hidden by a variable! <<if showSecondOption == true>>
    <<jump hiddenOptionNode>>
-> This is an option hidden by a different variable! <<if sunglassesCount > 4>>
    <<jump hiddenOptionNode>>
===

title: thisIsAnOptionNode
---
<<set $showSecondOption to true>>
Name: You chose the option!
===

title: hiddenOptionNode
---
Name: You were able to choose the hidden option!
===
```
Nodes start with `title: `  
Directly after title you need `---` to define it's body  
The final like of a node is `===`  
All the lines in between `---` and `===` are the lines of dialog!

Lines can start with a name! The first word before a `:` will be the name. If there is a space before the `:` it will not count as a name!  
ie, `David: hello!` will have `David` be the name. While `David Burgess: Hello` will NOT have a name, because there was a space before the `:`  
For VRCDialog, when a line of dialog has a name, it will try to move the dialog window to a GameObject in the scene with the same name. So if there was a GameObject named `David`, when the David dialog lines happen, the dialog window will move to that object.  
If lines don't have a name, or a matching GameObject can't be found, the dialog will instead appear in front of the player.

### Jumping to new nodes through dialog options
```
-> This is a node option
    <<jump anotherNode>>
-> This is also a node option  
    <<jump anotherAnotherNode>>  
```

### `<<if>>` statements for dialog options
Adding an if statement after a dialog option will cause that option to appear only if the statement returns true! This only works if you have your DialogVars setup, otherwise it will always return true. If no options return true, it will end the dialog.
```
David: Do you like me?
-> Yea <<if likesDavid == true>>
    <<jump likesDavidNode>>
-> Nah <<if likesDavid is false>>
    <<jump doesNotLikeDavidNode>>
-> Meh
    <<jump midAboutDavidNode>>
```
if statements aren't supported for skipping parts of dialog, ONLY for if an option will appear or not.
Currently only ONE conditional is supported per if statement.
`<<if var1 == 1>>` works. `<<if var1 == 1 && var2 == 2>>` does NOT work. `<<if var1 == 1>> <<if var2 == 2>>` does NOT work.

### Variable value types and Comparison Types
Var values can be `string`, `bool`, or `float`.  
If a string value is surrounded by quotes, ie `"a string"`, then everything between the quotes will be the variable. If not quotes are provided, it will add everything up to the first space. So `<<set $var to A String>>` will set var to `A`, while `<<set $var to "A String">>` will set `var` to `A String`
```
<<set $string to thisIsAString>>
<<set $stringValue = "thisIsAlsoAString">>
<<set $boolValue to true>>
<<set $boolValue = false>>
<<set $floatValue to 15>>
```
The system can usually automatically sort it out, just make sure when comparing values they match types.

#### Comparison Types
Floats: `>`, `>=`, `<`, `<=`, `==`, `is`(same as `==`)  
Bools: `==`, `is` (same as `==`)  
Strings: `==`, `is` (same as `==`)  
```
<<if $numberOfDucks >= 14>>
<<if $hasTooManyDucks is true>>
<<if $name == "DuckLoverYouCan'tStopMe!">>
```

### Setting Vars
```
Greg: I'ma give you my wallet
<<set $gregsWallet to true>>
<<set $money = $money + $gregMoney>>
<<set $gregMoney = 0>>
```
Variables must start with a `$`.

## Unsupported Features
Not all unsupported features will be listed here, I don't know what all of them are, but I will list the biggest ones  
If anyone feels like tackling adding support for any of these, feel free to make a pull request!
### No node nesting.
`->` can only be used as an option to jump to another node. Any dialog written below it will not run, and will probably break the parser.
```
title: node
---
Gilly: I'm a line of dialog!
-> This is an option
    Name: This is another life of dialog
    Name: A second line appears!
-> Another option!
    OtherBoi: Hoi
Gilly: I'm here too!
===
```
Will NOT work. To create similar behavior you would have to create a new node for each grouping of dialog. ie
```
title: node
---
Gilly: I'm a line of dialog
-> This is an option
    <<jump firstOption>>
-> Another option!
    <<jump anotherOption>>
===

title: firstOption
---
Name: This is another life of dialog
Name: A second line appears!
<<jump gillyContinues>>
===

title: anotherOption
---
OtherBoi: Hoi
<<jump gillyContinues>>
===

title: gillyContinues
---
Gilly: And I'm here too!
===
```

## Only one conditional per if statement
Currently only supports one conditional per if statement.  
`<<if var1 == 1>>` works. `<<if var1 == 1 && var2 == 2>>` does NOT work. `<<if var1 == 1>> <<if var2 == 2>>` does NOT work.

## Limited Variable Setting
Can only set, or if using set to add can only add one at a time.
``<<set $var to $var + 1>>`` will work, but `<<set $var to $var + 1 + 2>>`` will NOT work

## if statements not supported for skipping lines of dialog, only for displaying options
```
title: node
---
line 1
<<if $showMore == true>>
line 2
line 3
<<endif>>
line 4
===
```
Will NOT work
