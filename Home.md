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

## How this sample DLL was created?
* Create a New C# Class Library Project
* Add nuget reference to DotNetNuke.Core
* Add reference to System.ComponentModel.Composition
* Create new event handler class
* Implement event handler(s)
* Create helper method to write log file
* Copy DLL to Bin folder 
* Have a look at App_Data\Events.txt file
