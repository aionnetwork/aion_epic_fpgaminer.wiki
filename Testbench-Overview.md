# Testbench Overview
In order for others to help modify and improve upon the design, simple testbenches have been added to help users understand the functionality of each block.  These test benches are primitive in nature and much more verification is needed to ensure any changes do not have a larger consequence on the design.  It is recommended that users read the following documentation to get started. The LOCAL_TESTBENCH define in the design is used to guard between functional code and testing code.

[AION FPGA Architecture](https://github.com/aionnetwork/EpicAionFPGAMiner/blob/master/doc/arch/AION%20FPGA%20Architecture.pdf)

[AION Verilog Testbench](https://github.com/aionnetwork/EpicAionFPGAMiner/blob/master/doc/test/AION%20Verilog%20Testbench.pdf)

[AION FPGA Data Path](https://github.com/EPIC-BLOCKCHAIN/equihash/blob/master/doc/arch/AION%20FPGA%20Data%20Path.pdf)

## Testbenches
The major building blocks of the design are broken into individual testbenches along with an end-to-end testbench.  Details on the basic tests and expected outputs are detailed below.  Note that dumping of the memory is predominantly what the simulations output so that the user can quickly verify changes.  For more detailed analysis, use of a waveform viewer (GTKWave) is recommended.

### blake2b (tb_blake2b)
The blake2b module is parametrized with _NUM_INDEX_ which dictates the number of hashes to generate. Each of the hashes of 512bits are split into 2 writes to memory of 256bits. Inside the module lies the blake2b_core which does all the tough lifting.

For testing purposes _NUM_INDEX_ is set to 21'h7 which leads to 8 hashes while the full implementation uses 21'h1FFFFF. These along with the original hashes are displayed for the user to see. The blake2b_base_addr is used as the base of memory for writing which is incremented as more hashes are generated.

blake2b Ports:
* eclk, rstb: Clock and reset bar
* uart_done, uart_rdata: Header & Nonce received over UART communication port
* blake2b_start, blake2b_done: blake2b start and done signals sent to the equihash_state machine
* blake2b_base_addr: Base address location on where to write hash data
* wvalid, waddr, wdata, wtag: Write port with address and data qualified by a valid signal
* memc_cmd_full: Derivied from the app_rdy/app_wdf_rdy signals to ensure the MIG can accept requests


### radix & snoop (tb_radix_snoop)
The 2 modules are combined in a testbench which function as a number sorter.  

The radix block sorts numbers 4bits at a time (16 buckets) thus requiring 6 passes to fully sort the 21bits needed in the implementation. Each pass, memory is read and written back to a scratch buffer at a predetermined bucket location provided by the snoop block.

The snoop block listens in on memory write requests to determine the size of each bucket from the previous passes. Initially the snoop block counts the bottom 4bits written by the blake2b module but in subsequent stages, the snoop block listens in on the writes of the collision block.  Subsequent writing by the radix block causes the snoop block to listen in on the next 4bits thus always being able to know the location to write without having to dynamically allocate memory.

The test first fills memory with 32x21bit random data while enabling the snoop block.  The radix block is then started and each pass the next 4bits of data is sorted until the the last pass in which data is now fully sorted in ascending order.  After the initial data fill and subsequent passes.  Memory 0-31 and 32-63 are used as the memory surfaces and data is printed in columns.  Use the upper 32bits with indice information to track the data movements between passes.

radix ports:
* eclk, rstb: Clock and reset bar
* stage: 0 for blake2b and 1-9 for the equihash rounds
* radix_base_addr, radix_scratch_addr: Base and scratch memory address used in the radix sort
* radix_end: The final address to be read when searching
* radix_size: Unused for data width fixed at 256bits
* bucket[0..F]_base: Bucket write location for the radix sort provided by the snoop block
* raddr, rsend, rtag, rvalid, rdata: Read port with rsend qualifying address and rvalid qualifying data
* waddr, wvalid, wdata, wtag: Write port with address and data qualified by a valid signal
* memc_cmd_full: Derivied from the app_rdy/app_wdf_rdy signals to ensure the MIG can accept requests
* snoop_rst, snoop_pass: Signals the snoop block to reset it's counters as well as which 4bits to count buckets for

snoop ports:
* eclk, rstb: Clock and reset bar
* stage: 0 for blake2b and 1-9 for the equihash rounds
* bucket_cnt_rst: Signals the snoop block to reset it's counters 
* pass_cnt, pass_cnt0: Determines which bits to count buckets for. pass_cnt0 means the bottom bits (blake2b/collision) while pass_cnt+1 is used internally when pass_cnt0 is not active.  IE When radix is on its first pass, the snoop block should be looking at the next set of bits to count
* wvalid, wdata: Write port muxxed with the blake2b, radix and collision block so the snooping can happen
* bucket[0..F]_base: Bucket write location for the radix sort outputted by the snoop block

### collision (tb_collision)
The collision block reads through the radix sorted XOR data. When collisions are detected, Pair data and XOR data are written to memory for use in the next stage. A stream_buffer is used to hide latency caused when multiple collisions are found.

In the last stage, no XOR data is written to memory since any collisions signify a solution has been found.  Instead, the final pair is written to the binary_search buffer.  This causes a stall in the collision detection and the binary tree is searched until all 512 indices are found.  The binary tree is searched in a way where all 512 indices will be read in order back to back.  Leaf cells are detected by checking for the special header of 10'h3FF which is explained in detail in the Data Path documentation.

The collision test is divided into two parts. First when sorted data is presented to the collision module (ie Stage 1..8) and finally in Stage 9 when any collision signifies a solution thus a binary traversal occurs.  Data has been generated and over written in the testbench to ensure the logic functions as intended.

collision ports:
* eclk, rstb: Clock and reset bar
* stage: 0 for blake2b and 1-9 for the equihash rounds
* raddr, rsend, rtag, rvalid, rdata: Read port with rsend qualifying address and rvalid qualifying data. Internally the read port is shared between the collision_stream logic and binary_search logic
* waddr, wvalid, wdata, wtag: Write port with address and data qualified by a valid signal. Pair data and XOR data are written back to back when collisions are found
* stage_pair_base, stage_pair_end: Base address to start writing pair information too and output of the last written pair location to be saved for subsequent stages
* stage_cxor_base, stage_cxor_end: Current XOR data read start and end address in which to search for collisions
* stage_nxor_base, stage_nxor_end: Next XOR data write start location and output of the last XOR data written to be saved for subsequent stages
* stage_nxor_limit: The final address in which data can be written to before loss of XOR data occurs.  This is set to the MEM_BUF0/MEM_BUF1 size limit.
* uart_start, uart_data, uart_headernonce_send: Triggers the sending of the uart_data (256 pairs) as well as headernonce on the first index.

### equihash (tb_equihash)
This module ties all of the design together with the equihash_state module which contains the main state machine and memory pointer control logic.  The module also contains the mem_gasket module which combines the 3 write ports and 2 read ports used through out the design (blake2b W, radix RW, collision, RW).

The equihash test uses the LOCAL_TESTBENCH flag and overwrites some of the generated blake2b data to ensure only 3 collisions are found in the later stages.  Enabling trivial solutions allows the data to propagate to the end of the test since (3 Choose 2 = 3).  To run a full simulation would not be feasible using the current simulator but in this way, we are able to see stage 0 - blake2b, followed by stages 1..8 - radix & collision and concluded by stage 9 - radix & binary search.  Since 3 collisions are found in the last stage, 768 pairs of data are written out through the UART transmit port.  

equihash ports:
* eclk, rstb: Clock and reset bar
* uart_done, uart_rdata: UART receive data qualified by a done signal. uart_done triggers the equihash_state machine to begin and data to be flopped inside the blake2b module.
* uart_start, uart_tdata, uart_headernonce_send: Triggers the sending of the uart_data (256 pairs) as well as headernonce on the first index. This is driven by the collision_module
* mem_cmd_*: Xilinx Native command interface
* mem_wr_*: Xilinx Native write interface
* mem_rd_*: Xilinx Native read interface
* equihash_state_done: Interrupt signal when a full round has completed.
