Inspired by [Stack Overflow question »Missing iFrame view for Javadocs JDK 11+«][SO].

## Description ##

Inserts a navigation tree for modules, packages and types (interfaces, classes, enums, exceptions, errors, annotations) into the Javadoc pages of Java 11+.

[![JANITOR – Java API Navigation Is The Only Rescue][img]][img]

NOTE: Firefox only, at the moment. (See NOTE in [the script's library code][janitor-lib-code] for the reason why.)

## Installation ##

### Easiest & Quickest ###

  1. Go to [the scripts page][janitor-user-code] and select <kbd>Raw</kbd> there. This should start the installation process of your browser's userscript add-on
  2. Install
  3. Enjoy!

### Less easy & quick ###

  1. Create a new userscript in your browser's userscript add-on
  2. Go to [the scripts page][janitor-user-code] and select all the code there (with the mouse: <kbd>Left</kbd> at the beginning → <kbd>Shift</kbd>+<kbd>Left</kbd> at the end, not with keyboard's <kbd>Ctrl</kbd>+<kbd>A</kbd>!)
  3. <kbd>Ctrl</kbd>+<kbd>C</kbd> to clipboard
  4. Go to the new userscript created at 1. above
  5. <kbd>Ctrl</kbd>+<kbd>A</kbd> to select all (template) code there
  6. <kbd>Ctrl</kbd>+<kbd>V</kbd> to overwrite with the script's code
  7. <kbd>Ctrl</kbd>+<kbd>S</kbd> to save
  8. Enjoy!

[SO]: https://stackoverflow.com/q/51992347/1744774
[img]: https://i.stack.imgur.com/MoPlm.png
[janitor-user-code]: https://github.com/gerib/userscripts/blob/master/janitor/janitor.user.js
[janitor-lib-code]: https://github.com/gerib/userscripts/blob/master/janitor/janitor.lib.js