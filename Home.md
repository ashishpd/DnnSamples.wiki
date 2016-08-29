Welcome to the DnnSamples wiki!

**DNN Event Listener**

The purpose of this project is to show how developers can hook up to DNN System events. DNN has the system events for the following sub-systems:

* Files
* Folders
* Social Relationships
** Follow
** Friend
* Module
* Portal
* Profile
* Role
* Tab
* User

How this sample DLL was created?
1.  Create a New C# Class Library Project
1.  Add nuget reference to DotNetNuke.Core
1.  Add reference to System.ComponentModel.Composition
1.  Create new event handler class
1.  Implement event handler(s)
1.  Create helper method to write log file
1.  Copy DLL to Bin folder 
1.  Have a look at App_Data\Events.txt file
