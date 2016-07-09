Hello there,

you were probably redirected to this page from an issue you created.
We have limited time, so please **help us help you**.
We classify issue reports from users on four levels of provided detail.
The higher your level, the more priority we assign to your case.

## Level 0: "Help!!11 \<Feature\> doesn't work" and no details given
An issue with little or no background information is unlikely to be resolved.
If you don't have the time to write a detailed issue report, then why should we invest our time to figure out your problems?

So please tell us what it is that doesn't work and what you tried to make it work.

## Level 1: Detailed description and Log-Output
A detailed description of the issue contains for example the exact version of open62541 you used, the target architecture, what you are trying to achieve, and so on.

The log output of open62541 clients and servers should be made more precise by setting UA_LOGLEVEL to 100 or below.
Long logs can be posted here: https://paste2.org/

## Level 2: Wireshark dump and/or debug backtrace
If the source of the issue cannot be easily found in the logs, it helps to look at the actual traffic.
See the wiki page on [Wireshark](Capturing-traffic-with-Wireshark) on how to capture and decode OPC UA traffic.

If the issue results in a crash, you can also compile with debug information and post a copy of the debug **backtrace**.
For the GDB debugger, there are some good [tutorials](https://www.cs.cmu.edu/~gilpin/tutorial/). See the GDB documentation on how to [display backtraces](https://sourceware.org/gdb/onlinedocs/gdb/Backtrace.html).

## Level 3: Self-contained (minimally-size) code to reproduce the issue
The best way to work with bugs is to have a mimimal code example that reproducibly produces the issue.
Issues with code examples will get a lot more attention.