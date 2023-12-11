# How to modify BIOS (to clear CFG-Lock)

First, obtain the latest BIOS image from Lenovo (note that ThinkCentre M700s come in many flavors, some are Skylake, some are Skylake-S). Mine (model 10HY002WMG) has the following support page
- [Lenovo support](https://pcsupport.lenovo.com/us/en/products/desktops-and-all-in-ones/thinkcentre-m-series-desktops/thinkcentre-m700-tiny/10hy/downloads)
We'll work with the .rom file present in the ISO version of the FWKTBFA BIOS, from July, 2022.

## Tools needed
- LongSoft's [UEFITool](https://github.com/LongSoft/UEFITool) for Mac, which is a GUI app
- [ifrextractor](https://github.com/LongSoft/IFRExtractor-RS) from the same author
- chmod +x the ifrextractor download

## Steps to take
- open the .rom file with UEFITool, and search for the Unicode string "CFG"
- should look something like this:
![](https://lycabettus.files.wordpress.com/2023/12/pasted-graphic.jpg)
- right click on Setup and select "Save as is" (to a .ffs file)
- then use this command
`sudo ./ifrextractor /Users/<yourusername>/Downloads/File_DXE_driver_Setup_Setup.ffs`
