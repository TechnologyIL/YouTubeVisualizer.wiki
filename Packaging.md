**Windows PyInstaller (Auto Py to Exe)**

When you create a .exe on Windows with pyinstaller, there are things you have to consider. 
Firstly you need all the libraries used in the program installed.

Secondly you have to include the customtkinter directory, cv2 directory, googleapiclient directory manually with the --add-data option of pyinstaller. Because for some reason, pyinstaller doesn't automatically include datafiles like .json from the library. 

You can find the install location of the customtkinter library with the following command:

`pip show customtkinter`

A Location will be shown, for example: 
c:\users\<user_name>\appdata\local\programs\python\python310\lib\site-packages

Also you need to find the locations of cv2 and googleapiclient

Then add the library folder like this: 

`--add-data "C:/Users/<user_name>/AppData/Local/Programs/Python/Python310/Lib/site-packages/customtkinter;customtkinter/"`

`--add-data "C:/Users/<user_name>/AppData/Local/Programs/Python/Python310/Lib/site-packages/cv2;cv2/"`

`--add-data "C:/Users/<user_name>/AppData/Local/Programs/Python/Python310/Lib/site-packages/googleapiclient;googleapiclient/"`

_With Auto Py to Exe you would do it like this:_
![image](https://github.com/TechnologyIL/YouTubeVisualizer/assets/123074807/27e231bb-2816-4910-b0f9-61e1b550a4e4)

_For the full command you get something like this:_

`pyinstaller --noconfirm --onedir --windowed --add-data "<CustomTkinter Location>/customtkinter;customtkinter/" --add-data "<CustomTkinter Location>/cv2;cv2/" --add-data "<CustomTkinter Location>/googleapiclient;googleapiclient/" "<Path to Python Script>"`

`pyinstaller --noconfirm --onefile --windowed --add-data "<CustomTkinter Location>/customtkinter;customtkinter/" --add-data "<CustomTkinter Location>/cv2;cv2/" --add-data "<CustomTkinter Location>/googleapiclient;googleapiclient/" "<Path to Python Script>"`

`pyinstaller --noconfirm --onefile --windowed --icon "<Path to Python Icon>" --add-data "<CustomTkinter Location>/customtkinter;customtkinter/" --add-data "<CustomTkinter Location>/cv2;cv2/" --add-data "<CustomTkinter Location>/googleapiclient;googleapiclient/" "<Path to Python Script>"`

