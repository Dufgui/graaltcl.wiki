# Eclipse

ANTLR 4 IDE is an eclipse pluggin https://marketplace.eclipse.org/content/antlr-4-ide.

It is usefull in this project to edit Tcl.g4

To install, go to help, marketplace, and search for ANTLR 4 IDE.

Then add a XText nature to language project (right click on project -> configure -> convert to Xtext Project)
-> no need to do that anymore thanks to maven plugin

Now, each compilation in eclipse will generate a "antlr 4" directory in target/generated-sources.

You can now add 2 views in window -> show view -> Other... -> ANTLR4, one is to edit the .g4 file and the other one is to test the .g4 file with real senarios.

# Intelij IDEA

Use the plugin https://plugins.jetbrains.com/plugin/7358-antlr-v4

Feature list:
* syntax highlighting
* syntax error checking
* semantic error checking
* navigation window
* goto-declaration
* find usages
* rename tokens
* rename rules
