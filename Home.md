Welcome to StarDraft!


SFML 2.5.1 Download (latest version):
https://www.sfml-dev.org/download/sfml/2.5.1/

Simple SFML Tutorials:
https://www.sfml-dev.org/tutorials/2.5/

Mac Instructions:
https://www.sfml-dev.org/tutorials/2.5/start-osx.php
(There are also several installation tutorials on YouTube)


Linux Instructions:


0. Install gcc / sfml on your system (already done in the lab)

1. Download and extract the assignment zip file

2. Navigate to the assignment root directory

3. Use g++ compile the program with the following command:

   g++ src/*.cpp -Isrc -std=c++17 -o bin/sfml -lsfml-graphics -lsfml-window -lsfml-system -lsfml-audio  

4. This will place the executable 'sfml' inside the 'bin' folder

5. Change directory to the bin folder 'cd bin'

6. Run the sfml example program by typing

   ./sfml



Windows Instructions:


1. Download and install Microsoft Visual Studio 2019

2. Download the 32-bit version of SFML

3. Extract SFML to a folder on your computer with NO SPACES

   I highly recommend creating a folder c:\libraries and extracting there
   Resulting in: c:\libraries\SFML-2.5.1\ as the SFML dir
   
4. Create a Windows Environment Variable used by VS to point to SFML include dir:

   a. Click Start Menu

   b. Type 'env' and click 'Edit the environment variables for your account'

   c. Click 'new' and create:

      Name: SFML_DIR
      Value: C:\libraries\SFML-2.5.1 (or wherever SFML is installed)

   d. This step WILL NOT WORK if the env variable has spaces in it (yay windows)

   e. If you are on a lab machine, this step will not work, see below

   f. If you had visual studio open, you need to restart it now

5. Download and extract the assignment zip file from the 4300 website

6. Navigate to the 'visualstudio' folder inside that folder

7. Double click 'SFMLGame.sln' VS solution file, vs should launch

8. Click 'ok' to any warnings that might show up

9. If you are on a windows lab machine, step 4 doesn't work and you

   will need to manually edit the include directories for VS

   a. Right Click SFMLGame in the VS Solution Explorer

   b. Choose Properties

   c. Select 'VC++ Directories' on the left

   d. Under 'Include Directories' on the right, select the dropdown menu and click 'edit'

   e. Replace '$(SFML_DIR)\include' with 'YOURSFMLDIR\include' and click OK

   f. Under 'Library Directories' on the right, select the dropdown menu and click 'edit'

   g. Replace '$(SFML_DIR)\lib' with 'YOURSFMLDIR\lib' and click OK

10. You now need to tell Windows where to find the SFML .dll files by adding them to your 'Path' environment variable
    
   a. Click Start Menu

   b. Type 'env' and click 'Edit the environment variables for your account'

   c. Click the 'Path' Varialbe and click 'Edit'

   d. Click 'New' on the right-hand side

   e. Type either: %SFML_DIR%\bin  (if you did step 4 on your own machine)
               or: YOURSFMLDIR\bin (if you are doing this on a lab machine)

   f. Click 'Ok' to exit

11. In Visual Studio, switch from 'Debug' to 'Release' then right click SFMLGame project and click "Build"
    Debug mode is useful for debugging, but is much slower than Release mode

12. If everything was successful, no errors should pop up

13. To compile and run in one click, click "Local Windows Debugger" at the top of VS

Common Windows Errors:

- If it says SFML\Graphics.hpp not found, you didn't do steps 4 (or 9 if in lab) correctly
- If it says DLL not found, you didn't do step 10 correctly
- If it says couldn't find Windows SDK version:
  Go to SFMLGame Properties > General > Windows SDK Version > Dropdown > Select what shows up
