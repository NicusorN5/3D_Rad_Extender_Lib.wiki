Convers the entire float array to a string.

# Behiavour

Converts the entire float array numbers to a useable string. This function is internal, so it isn't exported.

# Definition 
```cpp
char * ParseStringFromFloatArray(float * args)
{
	char *str = new char[16383]; //Oh yes, that's how many arguments the args[] can have, as documented in 3D Rad's documentation.
	int s;
	for (int i = 0; ; i++)
	{
		str[i] = (uint8_t)args[i];
		if (args[i] == 0)
		{
			s = i;
			break;
		}
	}
	char * ret = new char[s+1];
	for (int i = 0; i <= s; i++)
	{
		ret[i] = str[i];
	}
	delete[] str;
	return ret; //This is prone to memory leaks if not used correctly.
	//Store the result in a separate string and then delete it.
}
```

# Notes
1.) Store the function returned char pointer in a separate variable, then delete it. Else you can experience memory leaks. See [ExecuteBatch](https://github.com/NicusorN5/3D_Rad_Extender_Lib/wiki/ExecuteBatch) on how to free the used memory by this function.