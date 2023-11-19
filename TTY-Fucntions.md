For now i just added one Function called "CMD"
if you know C++ it is like system() just for C# wit some extra stuff

We have 2 Arguements and 1 arguement that is set already.

if you call tty.functions.CMD() you have the first argument that is a string, here you will write the cmd command you want to execute:
```c#
tty.functions.CMD("ECHO Hey");
```
This wont wortk yet since we need a other string to set. "path" here you will enter the path where you want to execute the command. For example when we save amidewin to our Desktop and want to call it we need to set the command and the path to desktop. This will look like that:
```c#
tty.functions.CMD("filename.exe /MaybesomeArguments", "C:\\Users\\User\\Desktop");
```

Since i want to save some space i decided to use for the SerialChecker the CMD function too. The Only problem is that for the SerialChecker we need a output off the command we have executed. So i added a bool arguement to show the output off the command you have executed if need with ECHO OFF
So if you need the output for the command you have executed just call the function like that:

```c#
tty.functions.CMD("filename.exe /MaybesomeArguments", "C:\\Users\\User\\Desktop", true);
```

By Default the bool is set to false.