# Debugging signals

You'll notice that Chisel trims out signals that it thinks are unused (i.e. don't somehow get connected to an IO). If you don't want Chisel to get rid of a signal you along a path you haven't finished coding, try adding debug(signalName). 

--

# Fixed-Point Convenience Functions

For all DSPQnm's and DSPNums you can do: y = x.clamp(max) or y = x.clamp(rangeTuple) so if x exceeds some allowed range, a mux will force it to the max value/range. 

When you don't want to use the (default GeneratorParams) intWidth, fracWidth specified in complex params, you can do: gen.cloneType(newIntWidth,newFracWidth) instead of gen.cloneType()

--

[Chisel Cheatsheet](https://chisel.eecs.berkeley.edu/2.2.0/chisel-cheatsheet.pdf)