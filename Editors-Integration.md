VisualGrep allows to open found files in external editors but cursor doesn't move to the line containing the pattern found, some editors can be integrated to eliminate this limitation.

About Integration
====================

User must download some scripts and install them on a specific directory.

### Why scripts are not installed with VisualGrep distribution?

Apple sandbox rules require user _writes_ these files himself, application can read but **can't write** on scripts directory

Installation
============

1. Create (if not already exists) the directory `/Users/[Your user name]/Library/Application Scripts/com.visualgrep` (Replace `[Your user name]` with you real account name) **Since version 1.2.6 the path is `/Users/[Your user name]/Library/Application Scripts/com.visualgrep/editors`**
2. Download the scripts zip file from [editor-integration project](https://github.com/visualgrep/editors-integration/archive/master.zip)
3. Unzip the file onto the directory `/Users/[Your user name]/Library/Application Scripts/com.visualgrep`, be sure scripts files are inside directory not subdirectories

Supported Editors
==============

**The scripts assume applications are installed under /Applications directory, if this isn't true you must edit the scripts yourself**

* [Sublime Text 2](http://www.sublimetext.com/) 
* [TextWrangler](http://www.barebones.com/products/textwrangler/) (Command line tools must be installed otherwise integration doesn't work)
* [Komodo Edit 6.x](http://www.activestate.com/komodo-edit)

Third party Scripts
===================

The community can share their scripts creating a pull request after forking the project [VisualGrep Editors Integration](https://github.com/visualgrep/editors-integration)

Adding support to other editors
===============================

If your preferred editor isn't actually supported, you can create yourself a bash script and put on script directory.

### Bundle Identifier

It's necessary the file name is equal to the application **bundle identifier** plus the extension ".sh".

You can determine the **bundle identifier** executing the following command from Terminal.app; replace Finder with the name of your editor

`osascript -e 'id of app "Finder"'`

### Arguments passed to script

The script receives one or more triples, every triple consist of (in the order shown below)

1. The file full path
2. The line containing the found pattern into file
3. The column where pattern appears the first time in the line

We will be very happy if you decide to share your script with us

Common pitfalls
===============

- Be sure scripts have `execute` bit set, make a `chmod +x *.sh` inside script directory