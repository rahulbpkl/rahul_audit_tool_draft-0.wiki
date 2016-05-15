## RAT.jar

This package contains a jar file which checks the given code satisfies CERT coding standard. RAT.jar is used to process a large number of source code written in java. It won't compile and generate the class file, it will only verify any coding standard violation is present or not. So input should be an error-free(completed successful compilation) java file.
For some rules RAT will do an auto fix. 

##RAT manual

Open terminal go to the directory where rat.jar is present and type

```
java -jar rat.jar
```

You will get a menu like this

```
*****************************************************Main Menu********************************************
1- Batch Checking
2- Single file Checking
3- Semi Auto-Fix
4- Documentation
5- Change output file
6- Exit
**********************************************************************************************************
```
For Batch Checking hit 1 (Batch Checking is useful to automate the scanning process. Assume you have 100+ files)

```
Specify the output filename :
```

Here you have to specify a file name which will save the error report (Ex: errorlog.txt).

```
Enter the location to be scan :
```
Give a valid location of the source code. (Ex: /Samples)

It will generate a report of the coding violation present in the given directory.

```
*****************************************************Main Menu********************************************
1- Batch Checking
2- Single file Checking
3- Semi Auto-Fix
4- Documentation
5- Change output file
6- Exit
**********************************************************************************************************
```
For Single file Checking hit 2 (Single file Checking is useful when you have only one file)

```
Specify the output filename :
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

