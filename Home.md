Welcome to the Lexington wiki!

Here is a documentation of all commands currently added.

**BUGS: **

* Nearly every command will only accept 1 word at a time, if you try to give a command some parameters with spaces, all the characters up to the first space will be processed.

**COMMAND PARAMETERS: **

```
STRING
```

Default: everything you send into a command will be a string, this problem is high priority.

```
#var
```

Variables: get the variable “var” and send it’s contents to the command.

```
$file.txt
```

Files: get the file “file.txt” and send it to the command.

**COMMANDS: **

**OUTPUT: **
```
OUT.PRINT Hello
```

Prints a sting, in this case, “Hello”.  Do not add quotes in the code.

```
OUT.VAR VAR Hello
```

Set the “VAR” variable to “Hello”. Do not add quotes in the code.

```
OUT.FILE file.txt Hello
```

Write “Hello” to “file.txt”. Do not add quotes in the code.