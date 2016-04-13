# DSPFixed Fractional Width Mismatch 

You will most likely encounter this problem after a multiply operation. If you do some kind of multiply with say, 2x Q1.15 numbers (1 integer bit, 15 fractional bits), the product will be Q2.30 (2 integer bits, 30 fractional bits). If you try to assign the Q2.30 # to something that was originally specified to be Q1.15 (i.e. via RegInit, etc.), you'll get an error saying fractional widths don't match. Following a basic multiply, I keep full precision to give you the option of trimming to your desired precision. Maybe you want to propagate #'s with extra precision (and maybe not all 30 fractional bits, but instead, keep 18 of the fractional bits) until you have to store in memory, because that affects the quality of your block (SQNR, etc.). To trim, you have to use $ or $$. x $ 15 will perform a simple truncation to leave the result with 15 fractional bits. x $$ (15, OverflowType) performs a round half-up to 15 fractional bits, with your desired overflow handling (if it's possible). Trimming removes LSB fractional bits, which affect precision. This is different from x.shorten(range), which deals with removing MSB's and reducing dynamic range. To get rid of the fractional width mismatch error on reassignment, just make sure that you've trimmed the fractional bits of the LHS signal to match the fractional bits of the RHS signal. 

Note that $$ uses more logic than $, and there are other rounding modes that are yet to be supported. 

--

# Width=None or General Null Exception (When Getting Width) Error 

You might encounter a Width=None, null exception when you try to reassign to a literal. Unfortunately, you can't reassign to a literal, and Chisel's default error is not very useful to indicate that. One alternative to doing val x = DSPUInt(5) is to do something like (not recommended) val x = DSPUInt(max=5) [Note that this creates a node, rather than a literal], and then do x := DSPUInt(5). 

--

# := not defined on L class ChiselDSP.DSP___ and R class Chisel.___

Note that DSPUInt is not directly compatible with UInt, etc, because DSPUInt requires additional info (i.e. ranges, that UInt doesn't have). You can convert from DSPUInt to UInt by doing something like x.toUInt or use implicit conversion, but to convert a UInt to DSPUInt, you need to do DSPUInt(x,range) or DSPUInt(x,max).

--

# Delay Mismatch When You Haven't Used Pipe

Take a look at your GeneratorParams. If addPipe and mulPipe are non-zero, I've automatically pipelined additions and multiplications of DSPFixed types. Therefore, an operation with a sum or product and another signal will likely have mismatched delays. Either pipeline the other signal equivalently, or, if you don't want to pipeline your add/mul, set __Pipe to 0.   

--

# Range Consistency Error

Previous lines of code have used L in L := R. To ensure range consistency, L cannot be updated with an R of wider range. Move := earlier in the code! This error usually pops up when you reassign to a signal node. The node was already used as the input to some other operation, and the operation relied on known input ranges to infer output bitwidths & ranges. If you reassign a signal with a larger possible range to this node, the range inference previously performed will be wrong. In general, avoid signal reassignment where possible. Obviously, this will not work when you have feedback (simplest example is a counter). To get around this limitation, you need to explicitly specify the range of R to be equal to the range of L. Use L := R.shorten(L.getRange) for the types: DSPUInt, DSPSInt, DSPFixed, gen.

Note, I'll make it easier to do this via something like L := R.rangeOf(L) or similar in a future update. 