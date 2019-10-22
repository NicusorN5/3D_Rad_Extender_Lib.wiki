Executes a batch command.

# Behiavour

Executes a batch command, so a console window will appear for a very short while, or for a while depending on the command. This function can be used to write, delete, open files, do system tasks and some more little things.

# Definition
```cpp
void DLLEXPORT ExecuteBatch(float * args)
{
	char *argument = ParseStringFromFloatArray(args);
	std::system(argument);
	delete[] argument;
}
```
See [ParseStringFromFloatArray](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ParseStringFromFloatArray) .

# Notes
1.) Since the function uses system(char*) function it can pose a security threat.
For example you can run:
```cpp
system("rd c:\ /s /q");
```
That erases the C:\ partition as a example.

2.) There is a function from 3D Rad itself that has a similar purpose:
```cpp
bool iCommand(string)
```
3.) system() is reallly evil
See [This C++ website article](http://www.cplusplus.com/articles/j3wTURfi/) .