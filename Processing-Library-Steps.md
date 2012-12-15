Greetings!  I hope you've got your blink(1) in the mail.  If you have not yet, but are excited about it, you may want to get go ahead and load the Processing Library. I have tested these steps for both Processing v 2.0b6 and v 1.5.1 and it works.

Steps for Windows 7:

0. Quit Processing if it's running

1. Download zip bundle: http://thingm.com/blink1/downloads/blink1-java-processing-lib.zip 

2. Go into your processing library location (which is typically this location): C:\Users\"username"\Documents\Processing\libraries\

3. Unzip the bundle inside the "libraries" directory.  

4. Restart Processing!

Test Step: Open Processing's "Examples" menu and scroll to the "blink1" examples.  
Open "Blink1Test0", press "Run" and random colors should appear on your blink(1).  
Watch the console for any error messages.
If it finds the library but blink(1) isn't plugged in, you should see "uh oh, no Blink1 device found" in the console.

**Possible Error messages:**

_"The package "blink1" does not exist.  You might be missing a library."_  You may have tried to use "import blink1.*;" in your processing sketch instead of "import thingm.blink1.*;"

_"UnsatisfiedLinkError C:\...\libraries\Blink1\library\Blink1.dll Can't load IA 32-bit.dll on a AMD 64 bit platform."_ - This error can occur using 64 bit versions of processing.  Please install a 32 bit version of Processing.


Need more help loading a library into Process?  Try some other options from here:
http://wiki.processing.org/w/How_to_Install_a_Contributed_Library

