# Debugging signals

You'll notice that Chisel trims out signals that it thinks are unused (i.e. don't somehow get connected to an IO). If you don't want Chisel to get rid of a signal you along a path you haven't finished coding, try adding debug(signalName). 

--

[Chisel Cheatsheet](https://chisel.eecs.berkeley.edu/2.2.0/chisel-cheatsheet.pdf)