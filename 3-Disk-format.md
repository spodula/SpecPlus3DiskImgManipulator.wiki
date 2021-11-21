The +3 disk format is a subset of the CPM format used in the Amstrad CPC computers. 

#Low level format:
The disks used in the Spectrum +3 are 40 track, 9 sectors per track, single sided. 
With special formatting, other disk formats can be used. 

BY default, the following is assumed for Spectrum +3 disks:

* First track is reserved for the boot sectors
* Each CPM logical block is 2 sectors.
* The Directory entries take two blocks (So the sectors 1-4 of track 1)

You can change these assumptions in the bootsector (T0 H0 S1). This is a feature of the Amstrad CPM implementation.  
If the bootsector is left blank (All $e5), the defaults are used. 

##Bootsector values: 
  00    0 = +3 format 1=CPC system, 2=CPC data, 3=PCW range 
  01    Sidedness: 0=single sided, 1=double sided (Alternative sides) 2=Double sidded (Successive sides)   
  02    Tracks per side
  03    Sectors per track
  04    Sector size shift. 1=256, 2=512, 3=1024 ect
  05    Number of reserved tracks
  06    Block size shift 2=512, 3=1024, 4=2048 ect
  07    Number of directory blocks
  08    Gap length (RW)
  09    Gap length(Format)
  0A-0E reserved
  0F    Checksum fiddle byte for bootable disks.
   		
  Note, for the checksum all the bytes in the bootsector are added together (Ignoring any carries).
  This number should be:  
    * 3 = Spectrum +3 bootable disk
    * 1 = Bootable PCW9512 disk
    * 255 = Bootable PCW8256 disk
 If this value matches (3 for the +3), the sector is loaded to address $FE00 and $FE10 is jumped to. 
See the DOS BOOT section of https://worldofspectrum.org/ZXSpectrum128+3Manual/chapter8pt27.html for more information.

