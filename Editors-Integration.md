VisualGrep allows to open found files in external editors but cursor doesn't move to line containing the pattern found, some editors can be integrated to eliminate this limitation.

About Integration
====================

User must download some scripts and install them on a specific directory.

### Why are not scripts installed with VisualGrep distribution?

Apple sandbox rules require user _write_ these files himself, application can read but **can't write** on scripts directory

Installation
============

1. Create (if not already exists) the directory `/Users/[Your user name]/Library/Application Scripts/com.visualgrep` (Replace `[Your user name]` with you real account name)
2. Download the scripts zip file from [editor-integration project](https://github.com/visualgrep/editors-integration/archive/master.zip)
3. Unzip the file onto the directory `/Users/[Your user name]/Library/Application Scripts/com.visualgrep`, be sure scripts files are inside directory not subdirectories

Supported Editors
==============

[Sublime Text 2](http://www.sublimetext.com/) The script assumes Sublime Text is installed under /Applications directory, if this isn't true on your environment you must edit the script

[TextWrangler](http://www.barebones.com/products/textwrangler/) (Command line tools must be installed otherwise integration doesn't work)