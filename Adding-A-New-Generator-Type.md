# Adding a New Generator **Type**
### Below are instructions for adding a new generator **type** (subclass extended from Generator class)
These instructions cover the steps needed for the **implementation** of the extended subclass generators. For instructions on writing the actual new generator subclass itself, see [Writing New Generator Subclass](https://github.com/Xmodal/autonomX/wiki/Writing-New-Generator-Subclass#instructions-for-writing-a-new-generator-subclass)

NOTE: This only needs to be done once, before compiling, for every new **type** of Generator (subclass) that is added

* the subclass has to be included (#include "Subclass.h") header of main.cpp AND in AppModel.cpp;
* an insert should be added in AppModel.cpp Constructor method to instantiate GeneratorMeta in the model for this generator;
* > Look for comment "//// Add Every Generator (Subclass) Type Here ////"
* along with this previous point, a folder located in origin/autonomx/generators/ named after the string argument passed in the insert call above needs to exist (one folder per Generator type);
* > in this new folder, there should be a file named meta.json, which should contain at least a "racks" property. this defines the order of the properties that should technically already be defined in the C++ code. refer to generators/SNN/meta.json for an example;
* > if there are any help racks (those that appear in "Generator info" in the parameters view, in the GUI), they should be included in [generator_type]/help and linked in meta.json under the "help" property;
* in main.cpp, there needs to be a call to qmlRegisterUncreatableType with the generator class specified as a template argument; 
* > Look for comment "//// Register All Generator Types to QML Engine Here ////
* > see the preexisting calls for a reference - simply substitute in the type / name of new generator where appropriate; 
* in AppModel, the new generator type needs to call its constructor using the same format as the other generators listed below the comment “/// Add New Generator Type Here ////”
* Exposing enums
* > (if not using enums to define generator properties, this section can be skipped / removed from the meta.json file)
* > there are a number of things to consider when exposing enums that are used both in the back-end of the generator subclass and the GUI:
* > they should be defined in a distinct file, inside of a namespace, with the proper Qt macro calls and typedefs for it to be easy to use as a somewhat normal enum in the C++ code. you can see a working boilerplate in NeuronType.h;
* > in main.cpp, there is a call to qmlRegisterUncreatableMetaObject ; each enum that is used as a Qt property type (such as can be seen in SpikingNet.h) needs this call, and with this specific naming convention (notice we're passing in the staticMetaObject static property of the namespace that contains the enum, and not the enum itself; as well as the third argument "NeuronType" which specifies under what label the enum is called in QML);
* > in generators/SNN/meta.json, there is a third property of the root object called "enumLabels", which is an object with its property names correlating to the exact name of the enum declaration in C++ each associated to an array of strings used as ordered labels for the enum values; not defining a string list for any given Qt-exposed enum will (probably) create GUI oddities, although it likely won't do anything as far as the backend goes.