Welcome to the StickyNotes wiki!

# Introduction

The Stickynotes is a module for Moksha/Enlightenment desktop. The main reason of creating this module was to have an elegant and powerful sticky notes primarily for Bodhi GNU/Linux users. 
The Sticky notes was intented to be a very simple gadget for making notes on the screen but during the project creating the goal was extented to more sophisticated idea. There is also ability put the Linux command and have an outcome on the screen. The nice example can be commands like calendar, cal, ncal, system info, mail client mutt etc. Be aware of one thing though. It can't be an program with interactive mode! Only programs with outcome! 

Now some command examples:
 * calendar -l4 (shows events in 4 days)
 * ncal -b (shows calendar for one month)
 * date (shows the current time and date)
 * cat /sys/devices/system/cpu/cpu*/cpufreq/scaling_cur_freq (shows the current cpu* frequency)

Under the command entry is possible to set up the refresh period up to 1 hours (60 x 60)s.

![Command usage example](https://i.imgur.com/dBC2KEc.png)

The main sticky window for showing text was created as TEXTBLOCK type which allows HTML-like tags. This is great for text formating. You can look at this page for more info:
https://www.enlightenment.org/develop/legacy/program_guide/evas/textblock_objects

![Text formating example](https://i.imgur.com/9Dauv8w.png)


