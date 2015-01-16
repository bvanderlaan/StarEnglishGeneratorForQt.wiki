# Welcome to the StarEnglishGeneratorForQt wiki!

This is a streight forward python script used to generate Star English translation matrix so that one can test their application for translation support; that is find locations in their application where they forgot to wrap the string literal in tr() or qsTr().

This script takes a TS file and generates the star English translation strings.

You need to provide the TS file name to update.
Example:

    python createStarEnglishFile.py myApp_fo.ts

It will update myApp_fo.ts to use Star English strings and will save the orignally passed in file as myApp_fo.ts.org.


I made this tool out of necessity for use on a current project using Qt Quick. Figured I'd share.