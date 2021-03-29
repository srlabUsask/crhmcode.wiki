###  Building CRHM Command Line Version

#### Ubuntu and Linux Variants:
1. Checkout desired branch from this repository.
2. Download boost from https://www.boost.org/users/history/version_1_75_0.html
3. Decompress the downloaded boost archive. 
4. Place the boost_1_75_0 directory the release1.1 directory. 
5. Download spdlog from https://github.com/gabime/spdlog/tree/v1.x
6. Place the spdlog folder found in the /include directory into the release1.1 directory. 
7. Edit the makefile so that the boost version on the second line matches the version of boost you downloaded. ie BOOST = boost_1_75_0.
8. Run make. 
 