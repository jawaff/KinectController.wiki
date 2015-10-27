The completed and unfinished tasks for this project will now be organized through Trello.
https://trello.com/b/Yl1hPkId/kinectcontroller

* libfreenect and OpenNI need to be integrated into the project. libfreenect will act as the communication between the Kinect and our software. OpenNI will be used to make libfreenect easier to use and with more features. OpenNI essentially handles keeping track of skeleton ids and a bunch of other things. We at the least need to keep persistent skeleton ids.

* The ConfigParser needs to strictly just grab different sections of the config file. Then those sections should be handed off to other classes to be processed depending on what is in those sections. But there needs to be some separation between the gesture rules and the triggers. The gesture rules should be determined the same for the most part. It's hard to say what needs to happen though. The triggers will affect the Esper patterns for the gesture rules in only some cases. Those cases are when variable data needs to be passed to the UpdateListeners that Esper triggers. In other cases we can have constant data that is stored in the Trigger and Triggers classes. Maybe some other data management tool needs to be figured out?

* The EventFactory needs to be broken up a bit. It deals with far too much at the moment and could end up getting way too big. There needs to be some way to quickly turn logging on and off for particular gesture rules without going into the code (so users can debug their configuration files.) This factory also needs to have a unified list of Events that it must deal with. Maybe having those function pointer-ish things in Java will work out? We'd just need one list for the Event objects and another for the function pointers that will alter the Event objects.

* It has been found that Openni will be usable with this project even though Primsense has been bought out by Apple. There are still versions of Nite that still exist along with Openni. 

Referencial links for Openni related findings
https://github.com/occipital/OpenNI2
https://github.com/OniDaito/Seburo
http://cupofpixel.blogspot.com/2013/04/how-to-use-openni-2-nite-2-kinect-on.html
https://github.com/OpenKinect/libfreenect2/issues/243
https://github.com/PrimeSense/NiTEControls/tree/master/Wrappers/java/NiteControls.java/src/com/primesense/NiteControls

* InstallBuilder should be used to install the KinectController applciation, because it is available to Open Source projects for free and this project currently has no funds to work with. ;)