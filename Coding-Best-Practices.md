* Use *gen* instead of DSPFixed of DSPDouble

* FYI, GeneratorParams should only be set at the global level! (was designed for single-project runs, rather than multi-projects). To be fixed :(

* In general, it is a good idea to be explicit about defining signals under all possible conditions (i.e. when, elsewhen, **otherwise**). The alternative is to first specify a default value, and only manually assign values in when conditions as needed, but when you have nested when's, this gets hairy. Changing code and ensuring your logic is still what you expect can be painful, and you're prone to weird errors. Another alternative I prefer is to skip using when statements entirely, and do everything with muxes. That way, it's impossible to miss a conditional. 

* Minimize the amount of reassignments you make. For feed-forward propagation, you shouldn't need to make any reassignments (i.e. instead of using val y = RegInit(_); y := x, you can do instead val y = x.reg()). This will reduce the # of compile-time error message you'll likely see. 

* Don't have arbitrary numeric constants in your code. Everything should be parameterized/dependent on some initial set of parameters. Be smart about the constant values you do choose. Specifying some arbitrarily large initial signal width leads to inefficient hardware; you should determine what the signal range can possibly be based off of your design constraints.

* Be smart when using % and / for Chisel types. There are likely simpler ways to accomplish those tasks, rather than relying on ASIC/FPGA synthesis tools to drop in the right IP (which will most likely be overkill for what you need). For example, a mod operation x % n, where you guarantee x < 2n-1, can be performed with a simple subtraction + mux. For division by powers of two, consider shifting right.

 