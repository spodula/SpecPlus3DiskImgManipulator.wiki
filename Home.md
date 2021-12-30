Welcome to the SpecPlus3DiskImgManipulator wiki!

This program is used to manipulate Spectrum +3 disk images (.DSK format)

It is written in Java 11, (OpenJDK) with the Eclipse SWT toolkit.

## Usage:
Note, at least Java 11 needs to be installed.

start the user interface
  double click on icon. 

from the command line:
  java -jar DiskImageManipulator.jar

pre-load a disk:
  java -jar DiskImageManipulator.jar disk=/home/graham/test.dsk

run a script
  java -jar DiskImageManipulator.jar script=/home/graham/test.script

manipulate the disk without a script
  java -jar DiskImageManipulator.jar  disk=/home/graham/test.dsk cmd="cat" cmd="delete test.bas" cmd="cat"






## Docs:

[[DSK image format]]

[[3 Disk format]]

[[Scripting]]
