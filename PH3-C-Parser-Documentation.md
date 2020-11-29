# Documentation for the C++ parser

The program is written in C++98. It's input is a .caff file which could contain several .ciff files. We parse the .caff file, read it thoroughly and we use every information we can, to get out the useful information for our backend.

We use a switch case, which can decide if we are reading a 'header', 'credits' or 'animations' file. The header always declares how many 'animations' block should be expected. The 'animations' block contains the .ciff files, so the number of 'animation' blocks determine how many .ciff files have to be read. 