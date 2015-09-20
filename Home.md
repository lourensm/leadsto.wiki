# ABOUT
The leadsto repository contains the sources of the leadsto/ttlchecker software.

# STATUS
Initial set of files pushed to github on september 20, 2015.
On my home system, $ make nsis
creates an installer that works on windows 7.

# SETUP WINDOWS
1. Install cygwin on your PC. I used  
     CYGWIN_NT-6.1-WOW64 1.7.25(0.270/5/3) 2013-08-31 20:39 i686 Cywin.  
     You need more than the minimum set of packages cygwin installs, a.o. for "make".
* Install NSIS. I have MakeNSIS v2.46
* Install swi-prolog. I have version 6.4.1
* In cygwin, in the leadsto directory, type  
   $ make nsis


# TODO
1. Test whether Linux setup works.
2. Installation procedure for mac os x
3. Possibly push latest install_leadsto.exe as compiled by me.


