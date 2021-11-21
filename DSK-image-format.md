# DSK image format.

The DSK image format is originally created for Amstrad CPC disks. As spectrum +3 disks are just a special case of these, this is also the defacto format for these disks as well. 

## Links:

`https://www.cpcwiki.eu/index.php/Format:DSK_disk_image_file_format` 

## Format:
There is both a basic and extended format of disks. Extended format can be used for variable sector sizes and uPD765 status register results, so is the preferred version for copy protected disks. 

The first 256 bytes are the "disk information block".
There are two types, Normal and Extended
  
### Normal:
* 00-16 "MV - CPCEMU Disk-File\r\n"''
* 17-21 "Disk-Info\r\n"'
* 22-2f Name of the creator'
* 30    Number of tracks'
* 31    Number of sides'
* 32-33 Track size '
* 34-FF Unused'
  	
### Extended:

* 00-16 "EXTENDED CPC DSK File\r\n"'
* 17-21 "Disk-Info\r\n"'
* 22-2f Name of the creator'
* 30    Number of tracks'
* 31    Number of sides'
* 32-33 Not used'
* 34-FF For each track, one byte representing MSB of track size,  Eg, of the track length is 4864  (0x1300 = 9 sectors of 512 bytes + 256 bytes for the track header) then the byte would be 13

### From $100 onwards is the track data:
	For each track:
	00-0b "Track Info\r\n"
	0c-0f unused
	10    Track number
	11    Side number
	12-13 unused
	14    Sector size (1=256, 2=512, 3=1024 ect) 
	15    Number of sectors 
	16    Gap#3 length
	17    Filler byte

Next from 18 onward of the track info, is the sector list information.
Note that the sectors in the file are not necessarily consecutive (Indeed i have found they are mostly interleaved)  
This list is the same order as the data in the file
There are 8 bytes per record

* 00    Track (Equivalent to "C" parameter in the 765 FDC)
* 01    Side   (Equivalent to "H" parameter in the 765 FDC)
* 02    Sector ID (Equivalent to "R" parameter in the 765 FDC) (These are 1-9 for +3 disks, Others use $40-49 and $C0-C9)
* 03    Sector size  (Equivalent to "N" parameter in the 765 FDC) should be the same as #14 above
* 04    FDC status register 1 after reading
* 05    FDC status register 2 after reading
* 06-07 Actual data length of the sector in bytes

At the next $100 boundary, the actual data starts.
  this is just a stream of data for each sector in the same order and with the same size as the data above. 


## Example
`
00000000  4d 56 20 2d 20 43 50 43  45 4d 55 20 44 69 73 6b  |MV - CPCEMU Disk|
00000010  2d 46 69 6c 65 0d 0a 44  69 73 6b 2d 49 6e 66 6f  |-File..Disk-Info|
00000020  0d 0a 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000030  28 01 00 13 00 00 00 00  00 00 00 00 00 00 00 00  |(...............|
00000040  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
...
00000100  54 72 61 63 6b 2d 49 6e  66 6f 0d 0a 00 00 00 00  |Track-Info......|
00000110  00 00 00 00 02 09 4e e5  00 00 01 02 00 00 00 00  |......N.........|
00000120  00 00 02 02 00 00 00 00  00 00 03 02 00 00 00 00  |................|
00000130  00 00 04 02 00 00 00 00  00 00 05 02 00 00 00 00  |................|
00000140  00 00 06 02 00 00 00 00  00 00 07 02 00 00 00 00  |................|
00000150  00 00 08 02 00 00 00 00  00 00 09 02 00 00 00 00  |................|
00000160  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000170  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000180  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000190  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000001A0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000001B0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000001C0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000001D0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000001E0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
000001F0  00 00 00 00 00 00 00 00  00 00 00 00 00 00 00 00  |................|
00000200  e5 e5 e5 e5 e5 e5 e5 e5  e5 e5 e5 e5 e5 e5 e5 e5  |................|
...
`