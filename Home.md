# ABOUT
The leadsto repository contains the sources of the leadsto/ttlchecker software.

# STATUS
Initial set of files pushed to github on september 20, 2015.
On my home Windows system, $ make nsis
creates an installer that works on windows 7.
On my home Mac Os X system $ make instpl creates darwin.tgz that works on my own home system.

# SETUP WINDOWS
1. Install cygwin on your PC. I used  
     CYGWIN_NT-6.1-WOW64 1.7.25(0.270/5/3) 2013-08-31 20:39 i686 Cywin.  
     You need more than the minimum set of packages cygwin installs, a.o. for "make".
* Install NSIS. I have MakeNSIS v2.46
* Install swi-prolog. I have version 6.4.1
* In cygwin, in the leadsto directory, type  
   $ make nsis

# SETUP Mac OS X
1.I worked with SWI-Prolog version 7.3.6 for x86_64-darwin14.5.0.
* $ cd leadsto;make inspl
* extract or have a client extract darwin.tgz
* Make sure environment variable $SWIPL points to the SWI-Prolog executable.
* Run extracteddir/lt/bin/{leadsto, ttlchecker,...} 

The procedure still works Aprl 2016.

# TODO
1. Test whether Linux setup works.
* Possibly push latest install_leadsto.exe, darwin.tgz as compiled by me.


