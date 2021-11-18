###  Building CRHM Command Line Version

#### Ubuntu and Linux Variants:
1. Checkout desired branch from this repository.
2. Download boost from https://www.boost.org/users/history/version_1_75_0.html
3. Decompress the downloaded boost archive. 
4. Place the boost_1_75_0 directory in crhmcode/crhmcode directory. 
5. Download spdlog from https://github.com/gabime/spdlog/releases/tag/v1.9.2
6. Place the spdlog folder found in the /include directory into the crhmcode/crhmcode directory. 
7. Edit the makefile so that the boost version on the second line matches the version of boost you downloaded. ie BOOST = boost_1_75_0.
8. Run the make command. 
9. After the make command finishes the crhm program should be in the crhmcode/crhmcode directory. You can run this program from the command line.
 
#### Windows
1. Install MSYS2 following the directions found here: https://www.msys2.org/#installation
2. Checkout desired branch from this repository.
3. Download boost from https://www.boost.org/users/history/version_1_75_0.html
4. Decompress the downloaded boost archive. 
5. Place the boost_1_75_0 directory the crhmcode/crhmcode directory. 
6. Download spdlog from https://github.com/gabime/spdlog/releases/tag/v1.9.2
7. Place the spdlog folder found in the /include directory into the crhmcode/crhmcode directory. 
8. Edit the makefile so that the boost version on the second line matches the version of boost you downloaded. ie BOOST = boost_1_75_0.
9. From the start menu run "MSYS MinGW 64-bit" (You may need to "run as administrator").
10. In the MSYS MinGW console navigate to the crhmcode/crhmcode directory. 
11. Run the make command.
12. After the make command finishes you should have a crhm.exe file.
13. Using Microsoft Powershell or command prompt you can run the crhm.exe using a command line interface. 