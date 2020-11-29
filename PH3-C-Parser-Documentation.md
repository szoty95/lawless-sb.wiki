# Documentation for the C++ parser

The program is written in C++98. It's input is a .caff file which could contain several .ciff files. We parse the .caff file, read it thoroughly and we use every information we can, to get out the useful information for our backend.

### Block types in Caff
We use a switch case, which can decide if we are reading a 'header', 'credits' or 'animations' file. The header always declares how many 'animations' block should be expected. The 'animations' block contains the .ciff files, so the number of 'animations' blocks determine how many .ciff files have to be read.

### Binary->Decimal
Every header, credit or animation has a part which determines it's length. We have to pay attention when we are reading these data, because it is in binary format. So we have created a function, that creates a decimal number from a 8-byte-long binary number. This function comes in handy in other parts of the parsing as well.

### The reading process
When the next block is '**header**':
>* we read the magic word: CAFF
>* 

### Useful informations
We process the useful information and we give two different things for the backend for further use:
* First we generate a .ppm file, which is an image. This is the CIFF preview of the CAFF file. This will be pinned on the webpage by the frontend.
* Second we give a block of information which contains the height, the width and the tags of the image. This will also be useful for the frontend code.