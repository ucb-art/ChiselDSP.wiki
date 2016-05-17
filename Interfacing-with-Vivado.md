To start Vivado, enter into the (BWRC-specific) console:

```
source /tools/flexlm/flexlm.cshrc
setenv MTI_VCO_MODE 64
setenv SWT_GTK3 0
source /tools/xilinx/14.7/ISE_DS/settings64.csh
source /tools/xilinx/Vivado/current/settings64.csh
vivado
```

Create New Project 
Go through setup with everything as default. 

---

`make fpga`

Your Verilog file will be in `build/fpga/___.v`

In Vivado, there's a file tree on the left (Hierarchy tab of Sources). Tree has Design Sources, Constraints, Simulation Sources. 

Right click on Design Sources, Add Sources. Don't use Copy sources into project, so new Chisel updates will be used. 

Make sure the 3 squares are on your actual top module. (Can change by right clicking a module and setting as top). 

Testbench reset timing incorrect (changes before clk rising edge instead of after...) @ 3.9ns. Run w/ 16.2ns clk instead.

make debug FIXED=true VERILOGTB=true

In your top level directory, you'll have tb.v and constraints.xdc

tb.v maps step, peek/expect, and poke. 

Peek/expect are mapped to an expect macro in tb.v that compares with the peeked value in Chisel.

In the tree, Constraints/constrs_1 right click --> add constraints.xdc
Simulation Sources/sim_1 right click --> add tb.v

On the left side bar, under Simulation, click Run Simulation, and then Run Behavioral Simulation. 

Select signal, change radix; real -- Specify fixed + # of fractional bits to display in the right fixed point notation. 

Then run synthesis and rerun simulation, but this time, use post-synthesis functional simulation.

If it fails, it might be because of memory mapping, etc. 

Behavioral simulation verifies your code is functionally correct, but synthesis tools run through optimizations that might not do what you want. 



Add Register @ output. Use RegInit. 16.2ns (need reset)

