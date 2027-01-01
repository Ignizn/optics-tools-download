# Optics Tools: download

The Windows installer of the Optics Tools: nine tools for lens design behind one window. They take a lens from
its first numbers to its drawings: which lens a star camera needs, the lens itself, wavelengths and weights for the band, field points for the sensor, exposure
time and limiting magnitude of a camera, glass catalogues by availability, focus drift with temperature,
tolerances at the lowest cost, ISO 10110 drawings and a report of the finished lens. OpticStudio (2024 R1, with a licence for the ZOS-API) is
only needed for the steps that say so; everything else runs offline from the `.zmx` file.

This page holds the installer only. The installer is locked: it asks for a password, and the files inside it
are encrypted with that password. You get the password from the person who sent you here.

## Download and install

1. Open **Releases** (to the right of this text) and download `optics_tools_<date>.zip` of the newest release.
2. Unpack the zip and double-click `OpticsTools-Setup-<date>.exe`. Windows may show "Windows protected your
   PC" because the installer is not signed: click "More info", then "Run anyway".
3. Type the password, then Next, Next, Install. No administrator rights are needed.
4. Start **Optics Tools** from the Start menu. The button **Guide** takes the example lens through every step.

It installs into one folder of your user account (`%LOCALAPPDATA%\Programs\Optics Tools`) with its own Python
and every package: no Python has to be on the PC and no internet is needed. It runs on 64-bit Windows 10 and 11.
To remove it: Settings > Apps > Optics Tools > Uninstall.

`READ ME FIRST.txt` in the zip says the same and what to send when something goes wrong.

## The password

Please do not pass the password or the installed files on: the tools are shared for testing with the people
who were given the password.
