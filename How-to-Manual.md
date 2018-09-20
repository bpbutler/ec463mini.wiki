There are two pieces of code that run on the Pi: the car counter and the car logger. Both files run on bootup through a script "watch.sh" that is run by .bashrc.

"watch.sh" consists of two lines, each of which runs one of the two files.

The car logger file outputs to log.txt. A competent computer user can view these using a function such as "more", "cat", "less", etc. One note: Files are initialized, i.e. cleared and prepped for writing, on bootup; thus, one should scp files "log.txt" and "datafile.txt" before rebooting.

The file "log.txt" logs the number of cars that pass in each 2-minute period, starting almost immediately on bootup (given time for necessary processes to run)