Greetings!  I hope you've got your blink(1) in the mail.  If you have not yet, but are excited about it, you may want to get go ahead and load the Processing Library. I have tested these steps for both Processing v 2.0b6 and v 1.5.1 and it works.

Steps for Windows 7:
1. Download all four files from this location: https://github.com/todbot/blink1/tree/master/libraries

2. Go into your processing library location (which is typically this location): C:\Users\"username"\Documents\Processing\libraries\

3. Create a directory called "\Blink1\"

4. Then create another directory called "\library\"

5. Place all 4 files into that directory.  Make sure to restart Processing!

Test Step: Open the simple PDE from here:  https://github.com/todbot/blink1/blob/master/processing/Blink1ColorOrgan/Blink1ColorOrgan.pde  
Copy and paste the code into your blank Processing sketch and press run.  If it finds the library you should see "uh oh, no Blink1 device found" in the console.

**Possible Error messages:**

_"UnsatisfiedLinkError: no Blink1 in java.library.path"_ - You don't have all the files in the right place or the folder names were typed incorrectly.  Technically I was able to run it with just Blink1.dll and blink1.jar, but I added in all 4 files.

_"The package "blink1" does not exist.  You might be missing a library."_  You may have tried to use "import blink1.*;" in your processing sketch instead of "import thingm.blink1.*;"

_"UnsatisfiedLinkError C:\...\libraries\Blink1\library\Blink1.dll Can't load IA 32-bit.dll on a AMD 64 bit platform."_ - This error can occur using 64 bit versions of processing.  Please install a 32 bit version of Processing.


Need more help loading a library into Process?  Try some other options from here:
http://wiki.processing.org/w/How_to_Install_a_Contributed_Library


