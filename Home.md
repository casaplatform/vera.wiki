The Vera HTTP API is based heavily using UPnP idioms. I'm working towards automating device parsing and MQTT topic creation.


Vera uses XML files to define devices, services, and actions. Here's some references on those files:
* [Vera UPnP variables and actions](http://wiki.micasaverde.com/index.php/Luup_UPnP_Variables_and_Actions#SwitchPower1) - This goes over the actions for default devices on the vera and is a great starting point.
* [http://wiki.micasaverde.com/index.php/Plugin_Creation_Tutorial](Vera plugin tutorial)
* [Vera plugin creation by hand](http://wiki.micasaverde.com/index.php/Luup_Plugins_ByHand#Description_of_the_XML_files)
* [Vera Somfy plugin walkthrou](http://wiki.micasaverde.com/index.php/Luup_Somfy_Walkthrough) - This discuses what the specific files are for and how to modify them to create your own device.



TODO:
* Parse the vera service and device xml files to make it easier to add new device types to the vera service.