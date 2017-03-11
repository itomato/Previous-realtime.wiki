# Install appdmg

    npm install -g appdmg

# Clone Previous-DMG

    git clone git@github.com:itomato/Previous-DMG.git

# Generate DMG

Copy a new build of Previous.app from src/ to the Previous-DMG directory. 

Tip: For best results, enter the root of your Previous source directory, i.e., "previous-code" and clone within.

Edit the JSON if necessary, and run 'appdmg':

    appdmg previous.appdmg.json ~/Previous.dmg ; open ~/Previous.dmg

## Contents

* Previous.icns (I made this one to mimic the Peripherals boxes)

* background.png (snazzy hidden folder background)

* previous.appdmg.json (JSON package defs)

## Process

The build.sh script prepares the folder background image with a timestamp (YYYYMMDD) from background-base.png as background.png. This is referenced in the JSON file.
