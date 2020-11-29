# Documentation for the C++ parser

The program is written in C++98. It's input is a .caff file which could contain several .ciff files. We parse the .caff file, read it thoroughly and we use every information we can, to get out the useful information for our backend.

### Block types in Caff
We use a switch case, which can decide if we are reading a 'header', 'credits' or 'animations' file. The header always declares how many 'animations' block should be expected. The 'animations' block contains the .ciff files, so the number of 'animations' blocks determine how many .ciff files have to be read.

### Binary->Decimal
Every header, credit or animation has a part which determines it's length. We have to pay attention when we are reading these data, because it is in binary format. So we have created a function, that creates a decimal number from a 8-byte-long binary number. This function comes in handy in other parts of the parsing as well. It can be parameterized in the following way: (<binarynumber_variable>,<how_many_bytes_it_consists_of>). So not only 8-byte-long binary numbers can be formed into decimal values.

### The reading process
We read until we reach the end of file. The sequence of the blocks could be different from the default 'header-credits-animations'. There can be multiple blocks from any type. The header has to be first in the chain or the parsing will ultimately fail.

When the next block is '**header**':
>* we read the magic word: CAFF
>* we read the 8-byte-long header itself
>* we read the 8-byte-long 'number of animations' part, which we also turn into decimal form with our function
>* we store the 'number of animations' decimal number, because this determines how many animations(.ciff files) belong to this header
>* we read the next part

When the next block is '**credits**':
>* we read the 8-byte-long timestamp: the value of year is store in a 2-byte-long number, so we use once again our binary->decimal converter
>* we read the 8-byte-long length of the creator part, and we convert it to decimal values
>* we read through the creator
>* we read the next part

When the next block is '**animations**':
>Now this is a tricky part
>* we read the 8-byte-long duration
>* we read the .ciff file

Reading the **CIFF file**:
>* we read the magic word: CIFF
>* we read the 8-byte-long header size
>* we read the 8-byte-long content size and we convert it to decimal
>* we read the 8-byte-long width and we convert it to decimal for further uses
>* we read the 8-byte-long height and we convert it to deacimal for further uses
>* we read the caption and we store it for further uses
>* we read the tags and we store them for further uses
>* finally we read the pixels of the preview and we save them, because we create a preview picture of them for the frontend
*> we finish the .ciff file and read the next part (if there are any)

### Useful informations
We process the useful information and we give two different things for the backend for further use:
* First we generate a .ppm file, which is an image. This is the CIFF preview of the CAFF file. This will be pinned on the webpage by the frontend.
* Second we give a block of information which contains the height, the width and the tags of the image. This will also be useful for the frontend code.