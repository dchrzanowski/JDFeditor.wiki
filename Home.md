# Welcome to the JDFeditor wiki
###[JDFeditor Manual](https://github.com/Grimscythe1983/JDFeditor/wiki/Manual)
### JDFeditor v 1.2
GUI application for editing database files,<br>
specifically designed for the new JDF file format.<br>
(J)son(D)atabase(F)ormat<br>


Copyright (C) 2016 Damian Chrzanowski<br>
License : GNU Public License v3<br>
Check out my website at: http://damianch.eu.pn/ <br>


### Overview:
The purpose is to be a cross-platform, quick and simple database manager.<br>
Main goal is to provide developers with a tool<br>
to produce small to medium size databases efficiently.<br>
If you need a database at its simplest form, without any<br>
extra hassle of knowing how to access the produced library.<br>
Then JDFeditor is the right tool for you.<br>

JDFeditor is bundled with an easy-to-use Python library: jdf_lib.<br>
jdf_lib will quickly load the content of your database into a variable.<br>
All you need to know is the filename!<br>


### Usage:

#### Windows:

So far only from source code (easy enough): <br>
Make sure that you have python 2.7 installed.  [Python 2.7](https://www.python.org/download/releases/2.7/)  <br>

GTK3 library for windows is also necessary. Download the pygi-slimgtk.zip package from <br>
the [files section](https://sourceforge.net/projects/jdfeditor/files/) of the JDFeditor's Source Forge page.<br>
Inside of it there are 4 folders: py2.7-32, py2.7-64, py3.4-32 and py3.4-64.<br>
These folders are the libraries for Python 2.7 and 3+ 32/64 bit.<br>
Unpack the relevant (usually its either Python 2.7 or 3.4, 32 bit) into your &python&/lib/site-packages folder.<br>
&python& is the location of your python installation.<br>
Once python 2.7 is installed, just double click the downloaded jdf_editor.py file to launch the program.<br>


#### Linux:

Download the package, unzip wherever you would like it. Run JDFeditor.sh or jdf_editor.py,<br>
both files are made executable.<br>

* From a terminal run   ./JDFeditor.sh
* From a file manager (Nautilus/Thunar etc.) just doubleclick JDFeditor.sh

A good idea is to make a folder called 'bin' inside of your home folder.<br>
Anything inside of it can be launched without providing a full path.<br>
So that if you make a shortcut (launcher) on your desktop,<br>
you only need to type the command JDFeditor.sh, not a full path.<br>


#### Mac OS X:

So far I found out that these 2 packages need to be installed from the terminal:

* brew install gtk+3
* brew install pygobject3

Then just launch jdf_editor.py


#### TODO:

* object type cells
* undo / redo
* help section
* export/import sqlite
* export/import xml
* export/import csv


#### Known Issues:
* On linux, columns do not resize if there is a horizontal bar on the bottom of the window, this is a bug filed some time ago to Gnome....
* Searching rows by typing them in the database view posts errors, harmless but annoying.(fix in 1.2)
* Focus is lost when right clicking on a cell with a float or integer value


#### Change Log:
* version 1.2
    * fixed an incorrect shebang information
* version 1.1
    * added export html option, under the file menu section
* version 1.0
    * final release version



#### JDFlibrary uses the following libraries:

* JSON
* GTK+ 3
* pynsist 1.6  (coming soon, Windows only)
* Typodermic sofachrome font (logo)

Refer to the LICENSE file for details on licenses for the above mentioned.
