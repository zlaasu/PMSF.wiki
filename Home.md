Jak budować: https://github.com/Glennmen/PMSF/wiki/Getting-Started

+

Please read as update drill is slightly more complicated than usual

New requirements:

CLI PHP
CLI ImageMagick (not the PHP extension)
Removed in this version:

Spritesheet support (remote and local)
Upgrade instructions

Ensure you have a command-line copy of PHP installed, this is necessary to generate the new weather icons
Ensure you have ImageMagick installed. You can use yum or apt-get to install this on Linux.
If using non copyright safe icons, ensure you have the icons-pokemon folder in static.
Run npm install
Run npm run build (this will take a little longer as the icons are generated)
Sloppy fork

I have not yet tested this fork as I use Hydro-Monkey, however after looking at the code, I believe I have added support for it. I will need users to test and confirm this though.

Known issues

This PR will just get basic weather information, what it does not do is:

Update spawns if weather changes
Provide an overlay for current weather conditions on the map
If you wish to help out on either of these, please feel free :)

Suggestions

As always, I'm open to suggestions on how to make this more efficient, so if you have any, please let me know!
