Shows a MessageBox control.

# Behiavour

Shows a Message Box with these flags : MB_OK + MB_ICONINFORMATION .

The parameters are 2 strings: the message and a title.

This is a graphical representation on how the passes float array should look:

__Warning: This table may not containt 100 % correct values__

| Character value                          | T  | h   | i   | s   |    | i   | s   |    | a  |    | m   | e   | s   | s   | a  | g   | e   | \0 | T  | h   | i   | s   |    | i   | s   |    | a  |    | t   | i   | t   | l   | e   | \0 |
|------------------------------------------|----|-----|-----|-----|----|-----|-----|----|----|----|-----|-----|-----|-----|----|-----|-----|----|----|-----|-----|-----|----|-----|-----|----|----|----|-----|-----|-----|-----|-----|----|
| Numeric ASCII value stored in the float* | 84 | 104 | 105 | 115 | 32 | 105 | 115 | 32 | 97 | 32 | 109 | 101 | 115 | 115 | 97 | 103 | 101 | 0  | 84 | 104 | 105 | 115 | 32 | 105 | 115 | 32 | 97 | 32 | 116 | 105 | 116 | 108 | 101 | 0  |

As you see the strings are separated with the 0.

# Definition
```cpp
void DLLEXPORT MSGBOX(float *args)
{
    char *message = new char[255];
    char *title = new char[255];
    int i;
    for (i =0 ; i < 255; i++)
    {
        if ((int)args[i]) message[i] = (int)args[i];
        else
        {
            message[i] = 0;
            break;
        }
    }
    int j = 0;
    i += 1;
    for (; i < 512; i++, j++)
    {
        if ((int)args[i]) title[j] = (int)args[i];
        else
        {
            title[j] = 0;
            break;
        }
    }
    MessageBoxA(nullptr, message, title, MB_OK + MB_ICONINFORMATION);
    delete[] message;
    delete[] title;
}
```

# Notes
1.) The strings lenghts are a maximum of 254 characters (255th character is \0 ).

2.) The message flag is : MB_OK + MB_ICONINFORMATION , so there will be an information icon and a ok button.

3.) Parameters from a specific point of view are string,string, but because of 3D Rad's limitation there's only a float* as a parameter.