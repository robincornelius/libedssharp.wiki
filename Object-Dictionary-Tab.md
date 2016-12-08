The Object dictionary tab is the heart of the application. It allows the user to add,edit or delete any object dictionary entry. It does not enforce strict CanOpen compliance but it does guide you in the correct direction.

There are 3 main groups of entries :-
* Compulsory objects
* Optional Objects
* Manufacturer Objects

Compulsory objects are the required objects for a CanOpen node to function. This usually contains 3 items for index 0x1000,0x1001 and 0x1018.

Optional objects are objects that are specific to one or more CanOpen profiles. As a minimum the DS301 profile is usually implemented. This provides the data needed for EMCY messages, Heartbeat and guarding messages, SDO parameters and RX and TX PDO mappings and setup.

Additional profiles may be added to support additional features such as analogue ins/outs, digital ins/out etc

Manufacture objects are any extra objects that a device creator adds to a device but are not specific to a profile. 

## Using the editor

Simply click on one of the objects in one of the 3 lists and the details will be displayed on the right hand side. Objects that are disabled will be shown in a faded grey color. NB disabled objects will not export but will save in the XML file.
If you right click on a specific object a context menu will be shown with the following options

* Add new object
* Delete object
* Disable object

Add new object allows you to add a new item to the object dictionary. After clicking on it a dialog window will open

![New OD Index dialog](https://github.com/robincornelius/libedssharp/blob/master/Images/newod.png) 

First choose the index that you require for your new object, it can be anything within the CanOpen object dictionary range from 0x1000-0xFFFF although some entries may be outside the CanOpen specification

Next give your object a name, the name will appear in the object dictionary, the eds file and also form part of the C name that is used if you use the CanOpenNode exporter.

Object type, 3 major object types are supported :-
* Var - A regular variable
* Array - An array of 1 or more regular variables
* Rec - A group of different regular variables, all may be different types and all may have unique names

Data type - This only applies to a VAR or a ARRAY object, this is the either the type of the variable for VAR or the type of all the sub indexes for ARRAY. 

Finally if you are creating an ARRAY you can choose how many sub indexes to create. NB arrays *always* have subindex 0 as a unsigned8 that sets the max subindex of the array.

After you are happy press "Create", or "Cancel" to quit this screen





