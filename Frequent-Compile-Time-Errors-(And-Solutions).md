Fractional width mismatch (why and how to fix)
Since a couple of you have asked about this:

If you do some kind of multiply with say, 2 Q1.15 numbers (1 integer bit, 15 fractional bits), the product will be Q2.30 (2 integer bits, 30 fractional bits). If you try to assign the Q2.30 # to something that was originally specified to be Q1.15 (ie via RegInit, etc.), you'll get an error saying fractional widths don't match. You have to use $ or $/$ (get rid of /; piazza doesn't like double dollar signs) to trim the Q2.30 number back to something like Q2.15. $ does a simple truncate to 15 fractional bits. $/$ does a round half up (normal math rounding) depending on what the 16th fractional bit from the left is. Basically $, $/$ (or alternatively, trim -- I'm not consistent with its usage though) deal with removing LSB fractional bits (affecting precision), while x.shorten deals with dynamic range (getting rid of MSB fractional bits -- ignoring possible overflow). 

Note that rounding options shouldn't be limited to just truncate or round half up, but I haven't gotten around to implementing the other rounding modes... Let me know if you want them... Also, round half up uses more logic.

Add and subtract use the fractional, integer bits of the inputs (assuming they match, or they take the largest of the two fractional, integer bits if the inputs don't match).

Also, you guys should maybe think about where the best place to trim is. Maybe you want to propagate #'s with extra precision (and maybe not all 30 fractional bits, but instead, keep like 18 of the fractional bits or something) until you have to store in memory, because that affects the quality of your block.