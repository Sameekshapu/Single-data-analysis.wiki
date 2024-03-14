Welcome to the Single-data-analysis wiki!


![Screenshot from 2024-03-14 16-36-07](https://github.com/Sameekshapu/Single-data-analysis/assets/109358747/517aca9f-da0d-4cd4-a40c-6c987a8ffb8d)

This is the data path which was designed in the previous lectures where every instruction is completed in a single cycle. 

So all activities begin with a new address in PC and the
cycle ends by updating the PC value as well as updating the state of the whole processor in register file and memory. 

So these are the three problems which we have noticed that
the slowest instruction pulls down the clock frequency; if there is a wide disparity in the timings of various instructions then the whole set of instructions will be running as slow as an instruction so that is the difficulty with such a design approach.

And secondly, resource utilization is poor. 

Apart from having a full fledge ALU we had to use two adders and we had to keep the instruction memory and data memory separate because in that type of design it is not possible to work with single memory from where you fetch an instruction and then later on fetch data also so that we will not work out.


