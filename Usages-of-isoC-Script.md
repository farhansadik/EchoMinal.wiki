# How to compress or decompress a ISO File

### How to Archive / Create a ISO File
1. Redirect to your current file
    example ~ `cd /sdcard/Pictures/` <br>
**OR** <br>
*. Copy your file on **Home** Folder <br>
    example ~ `cd /sdcard/Pictures/ && cp -rv * $HOME/Pictures/` <br>
2. Run Script
    1. type `isoc`
    2. select option `1`
    3. enter file name **without** extension. example ~ `my_file` 
    4. :) Now you can see, compressing zip.
3. Enter `ls` or `ls <file_name>` to verify the file.

### How to Extract/Decompress a ISO file
1. Redirect to your current file
    example ~ `cd /sdcard/Pictures/` <br>
2. Run Script
    1. type `isoc`
    2. select option `2`
    3. enter file name **with** extension. example ~ `my_file.iso` 
    4. :) Now you can see, decompressing file.
3. Enter `ls` or `ls <file_name>` to verify the file.
4. To delete the **archived* file, type `rm <file_name>`

## Develpoment
**Created By,** 
_Farhan Sadik_ <br>
**Development By** 
_Square Development Group_
