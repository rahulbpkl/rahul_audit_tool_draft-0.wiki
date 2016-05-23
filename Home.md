## RAT.jar

This package contains a jar file which checks the given code satisfies CERT coding standard. RAT.jar is used to process a large number of source code written in java. It won't compile and generate the class file, it will only verify any coding standard violation is present or not. So input should be an error-free(completed successful compilation) java file.
For some rules RAT will do an auto fix. 

##RAT manual

Before starting the tool verify whether it is configured properly or not by typing rat -h in the terminal. If you are getting manpage properly then the configuration is proper.

```
rat -h
```

You will get the help page.

#####Batch Checking 


Batch Checking is useful to automate the scanning process. Assume you have 100+ files 

```
rat -b <DirName>
```

Give a valid Directory location of the source code. (Ex: /Samples)

It will generate a report of the coding violation present in the given directory. You can access the error log(errorlog.txt) which will be in the home folder.

 
#####Single file Checking

Single file Checking is useful when you are coding

```
rat -s <FileName>
```

Here you have to specify a file name which will save the error report (Ex: errorlog.txt).

```
Enter the filename(ending with .java):
```
Give a valid java file name (Ex: HelloWorld.java) 

In terminal, you can see the result

If you hit 3 you will enter to auto fix menu

```
Enter the filename(ending with .java):
```
This option will take the file which you want to do auto fix
```
*****************************************************Quick Fix Menu********************************************
1- MSC01J
2- DCL00J
3- DCL00J
4- DCL00J
6- Exit
**********************************************************************************************************
```

Select your option eg choose 'while.java' as the input file and select MSC01J for quick fix you will get a message like this
```
MSC01-J. Do not use an empty infinite loop. Error at line 4
**********************************************************************************************************
while (true) {
}

**********************************************************************************************************
An infinite loop with an empty body consumes CPU cycles but does nothing. According to cert standard programs must not include infinite loops with empty bodies.
The new code will add ' Thread.yield();' to the empty while
Do you want to continue (Y/N) ?

**********************************************************************************************************
```
Choose Y then it will automatically correct

Some options you can see a message like "Not implemented". This tool is in the development phase and we will solve it soon.
