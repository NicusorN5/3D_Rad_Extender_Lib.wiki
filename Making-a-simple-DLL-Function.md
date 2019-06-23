The purpose of this 'tutorial' is how to make a simple function that can be called from 3D Rad. The function will be named MyFunction and it will add the first two values into the third one.

# What do you need
* 3D Rad v 722
* Any C/C++ compiler (I recommend using Visual Studio C++'s compiler)
* Some average or higher IQ

# The Library

To make a new library you need firstly to make a new project in your IDE (Code::Blocks or VS for example).

Then you will need to write 2 files: and header and a  source code file.

## lib.h
```cpp
#pragma once
#define DLL_EXPORT __declspec(dllexport)

extern "C"
{
   //Write your function prototypes here
   void DLL_EXPORT MyFunction(float *args);
}
```
## lib.cpp

```cpp
#include "lib.h"

void DLL_EXPORT MyFunction(float *args)
{
   args[2] = args[0] + args[1];
}
```

## Explaining the code

You will ofcourse need to put the functions into the export table to make them avalable.

For functions that are used by 3D Rad:
1. The function return type does not really matter, use the float array values to return your value.
2. Functions that are used by 3D Rad only take a float pointer used as a array.
3. Float array values are modified by:
```cpp
void iDllArraySet(int,float);
float iDLLArrayGet(int);
```

## 3D Rad Script
**NOTE: This is taken from the second commit of this repository**
```cpp
///This project is made to demonstrate how to call a library function for

int DllHandle =0; ///Dll memory handle
string Text = ""; //text to be displayed!
int TEXT_OBJ = OBJ_0; //TextPrint object.

void Main() ///Main function
{
   if(iInitializing()) ///Checks if the script is running for the first time
   {
      DllHandle = iDLLLoad(".\\3DRad_res\\objects\\Script\\3DRadExtender.dll"); ///Loads the library
      if(DllHandle == 0) ///If loading failed
      {
         Text = "Dll Loading failed!"; //Set the text.
      }
   }
   else if(iDeinitializing()) ///Checks if the script is running for the last time
   {
      if(DllHandle != 0) //Checks if the Dll is loaded
      {
         iDLLUnload(DllHandle); //Frees memory.
      }
   }
   else
   {
      ///The output value is : c = a +b
      /// Where c = array[2]
      /// a = array[0]
      /// b = array[1]
      if(DllHandle != 0) //Checks again if loading failed.
      {
         //Define our variables.
         int a = 100; 
         int b = 5;
         iDLLArraySet(0,a); // DllArray[0] = a
         iDLLArraySet(1,b); // DllArray[1] = b
         iDLLCall(DllHandle,"MyFunction",0); //// DllArray[2] = DllArray[0] + DllArray[1]
         int c = iDLLArrayGet(2); // c = DllArray[2]
         Text = "Result: "+c; //Set the text.
      }
      iObjectTextSet(TEXT_OBJ,Text); //Print the text.
      iScriptStop(); //The job is done, so what? Stop the script.
    }
}
```

# Next Steps

You may consider making more advanced functions, like showing a Message Box, writing/reading a file, opening a file, executing a batch command, etc.