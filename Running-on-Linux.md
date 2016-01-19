To run Kode on linux you need to install wine. This varies between distros but for Debian Based(Such as Ubuntu) you can use:  
`sudo apt-get install wine`  
After you have installed wine, Run the following commands:  
`WINEARCH=win32 WINEPREFIX=~/.wine32 winecfg`  
`cd ~/ && ­wget http://winetricks.googlecode.com/svn/trunk/src/winetricks`  
`env WINEPREFIX=~/.wine32 winetricks dotnet45`  
This will download and install .Net up to version 4.5.  
Occasionally, You will get "This program has crashed" type dialogs, Ignore them(But dont close them until after the current installer has finished) and continue the install as usual.  
The script will prompt you to download and copy several installers. It opens the browser and the correct folder automatically so no thought is needed.    
After you have done all this, You can run Kode by entering the following into the terminal(After navigating to the folder with 'Kode.exe' in it):    
`env WINEPREFIX=$HOME/.wine32 wine KoDE.exe`  
A launch script will be included in the next public release.  