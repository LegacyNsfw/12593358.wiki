If you want to dig into a different operating system, here's how I got started on this one.

1) Use PCM Hammer to extra the .bin file from your PCM.
1) When loading the .bin file, leave the ROM segment as-is and create a RAM segment at 00FF0000 - 00FFFFFF.
1) Copy the Segments() function from this IDC file into a file of its own, and run it. This will split the existing ROM segment into a few smaller segments with somewhat-meaningful names.
1) Turn the first 8 bytes bytes into 4-byte values. The first one is the address of the stack pointer, and the second one is the address of the code that executes when the PCM is powered up.
1) Jump to that code and press 'C' to disassemble it.
1) Convert pretty much everything that is NOT in the Parameter or Calibration segments into code. I created a keyboard macro that did Ctrl-U (find next unexplored byte) and then C (convert to code). Then I just held the macro key down and watched the code unfold.

1) Get an XDF for your PCM's operating system, use the script to generate an IDC file from it, and run that IDC file. Now all of your tables and constants are defined.

1) Work through the list of curve tables. If the input is something intereting, like MAP or ECT or RPM, find out where that value comes from. Initially I was naming things with a ? at the end, but if "RPM?" was used in two places for a table that took RPM as an input, I'd remove the question mark.

1) Find the big table of OBD2 PIDs and function pointers. I suspect it will probably be close to where mine was, at 0x1F70, but it may not be in exactly the same place. The pattern of bytes is pretty distinctive, it rougly repeats every 8 bytes, the first two bytes are a number that increases steadily (that's the PID), the next two bytes just have a couple of bits set, and the next four bytes are a pointer to some code. (I didn't even know what I was looking for when I first stumbled on it, but it didn't take long for the pattern to emerge.)

1) Edit the Generate-PidLabels.ps1 script, putting in your file name and the location of that big PID table.

1) Run powershell script, then run the IDC script.

1) Work through the list of PIDs. If it's an interesting parameter, look at the code that fetches the PID and see if you can tell which RAM locationt he value comes from. Most of those functions just scale the RAM value and return it, so they're pretty simple.

1) Stare at code, label things (even if you're just guessing) and try to figure stuff out. I don't play slot machines but I assume it's a similar experience. Hours of near-boredom punctuated by an "Ah-ha!" moment that is just barely rewarding enough to make all of that tedious work worth the trouble. 

1) If you find something interesting, post about it on PcmHacking.net.