# Testbench Overview
In order for others to help modify and improve upon the design, simple testbenches have been added to help users understand the functionality of each block.  These testbenches are primitive in nature and much more verification is needed to ensure any changes do not have a larger consequence on the design.  It is recommended that users read the following documentation to get started.

[AION FPGA Architecture](https://github.com/aionnetwork/EpicAionFPGAMiner/blob/master/doc/arch/AION%20FPGA%20Architecture.pdf)

[AION Verilog Testbench](https://github.com/aionnetwork/EpicAionFPGAMiner/blob/master/doc/test/AION%20Verilog%20Testbench.pdf)

[AION FPGA Data Path](https://github.com/EPIC-BLOCKCHAIN/equihash/blob/master/doc/arch/AION%20FPGA%20Data%20Path.pdf)

## Testbenches
The major building blocks of the design are broken into individual testbenches along with an end-to-end testbench.  Details on the basic tests and expected outputs are detailed below.  Note that dumping of the memory is predominantly what the simulations output so that the user can quickly verify changes.  For more detailed analysis, use of a waveform viewer (GTKWave) is recommended.

### blake2b
The blake2b module is parametized and with _NUM_INDEX_ which dictates the number of hashes to generate.  For testing purposes this is set to 21'h7 which leads to 8 hashes while the full implentation uses 21'h1FFFFF.  Each of the hashes of 512bits are split into 2 writes to memory of 256bits. These along with the original hashes are displayed for the user to see. The blake2b_base_addr is used as the base of memory which is incremented as more hashes are generated.

blake2b Ports:
* eclk, rstb: Clock and reset bar
* uart_done, uart_rdata: Header & Nonce received over UART communication port
* blake2b_start, blake2b_done: blake2b start and done signals sent to the equihash_state machine
* blake2b_base_addr: Base address location on where to write hash data
* wvalid, waddr, wdata, wtag: Write port with address and data qualified by a valid signal
* memc_cmd_full: Derivied from the app_rdy/app_wdf_rdy signals to ensure the MIG can accept requests


### radix & snoop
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

### collision


### equihash
