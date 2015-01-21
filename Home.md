Welcome to the xibo-dotnetclient wiki!

========================================================
Release notes about this Branch of Official Xibo project
========================================================

This is the compilable version of Xibo Signage donet client. The folder contains the VS2012 exp.ed. solution and the CefGlue Branch 2171 v 32bit (chrome component) compiled libraries. 
This client works only for 32bit Windows O.S.

The Cef sources are also compiled with VS2012.


==============================================
compile notes for next unreported versions
==============================================

to compile the source, get the Xilium CefGlue code
http://cefbuilds.com/   stable release Branch 2171  (20/01/2015)  choose 32bit version.

Get the code from Xilium.CefGlue on github. (The one I used was c3d674a3a8)
Open the Xilium.CefGlue solution in VS2012
Remove or don't build the CefGlue.Demo.GtkSharp project (it didn't interest me & I didn't have the needed libraries)
In the Configuration Manager, select Active Solution Platform to be x86

to get the files: Xilium.CefGlue.dll and Xilium.CefGlue.WindowsForms.dll
and copy into the folder cefglue at the xibo-dotnetclient-master level.