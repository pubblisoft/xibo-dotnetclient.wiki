Welcome to the xibo-dotnetclient wiki!

to compile the source, get the Xilium CefGlue code
http://cefbuilds.com/   stable release Branch 2171  (20/01/2015)  choose 32bit version.


Get the code from Xilium.CefGlue on github. (The one I used was c3d674a3a8)
Open the Xilium.CefGlue solution in VS2012
Remove or don't build the CefGlue.Demo.GtkSharp project (it didn't interest me & I didn't have the needed libraries)
In the Configuration Manager, select Active Solution Platform to be x86

to get the files: Xilium.CefGlue.dll and Xilium.CefGlue.WindowsForms.dll
and copy into the folder cefglue at the xibo-dotnetclient-master level.