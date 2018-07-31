# Welcome to the EpicAionFPGAMiner wiki!

## Overview:
This wiki is still under construction and will cover a step by step guide to generating a working FPGA bitstream on the Xilinx KC705 development kit. The guide requires the following:

> Development Board: Xilinx KC705

> PC: Capable of running Xilinx Vivado and functioning 2 x USB 2.0+ port (JTAG & UART)

> OS: Ubuntu or Windows

> Software: Xilinx Vivado 2017.4+


### Prerequisites
Please follow your FPGA board's installation guidelines which generally include drivers and software packages needed to develop on the board.  The basic drivers and dipswitch setup for the KC705 can be found below in the "KC705 Getting Started Guide" and key pinouts can be found in the "KC705 User Guide".  A link to Xilinx Vivado 2017.4 can be found below as well as a simple terminal program for serial communication

- Board Drivers
- Xilinx Vivado
- Terminal Software for debug

[KC705 Getting Started Guide](https://www.xilinx.com/support/documentation/boards_and_kits/kc705/2014_2/ug883_K7_KC705_Eval_Kit.pdf)

[KC705 User Guide](https://www.xilinx.com/support/documentation/boards_and_kits/kc705/ug810_KC705_Eval_Bd.pdf)

[Xilinx Vivado 2017.4 Install](https://www.xilinx.com/support/download/index.html/content/xilinx/en/downloadNav/vivado-design-tools/2017-4.html)

[TeraTerm](https://ttssh2.osdn.jp/index.html.en)

## Creating a new Project

Startup Xilinx Vivado and create a new project (File->New Project).

* Project Type: RTL Project
* Add Sources: Can be skipped since we will be doing this at a later stage.
* Add Constraints (Optional): Can be skipped since we will be doing this at a later stage.
* Default Part: Please select your FPGA carefully ensuring part number and speed grade are correct.  For the KC705, the board is listed under the "boards" tab.
* Click Finish to generate the project

**INSERT IMAGE to wiki_new_project.png**

## Adding Xilinx IP

The following steps will add in the 3 Xilinx IP needed for the design.  Please navigate to the IP Catalog (Found in Project Manager) to being generation of the IP. IP configuration files *.xci are provided in the repository at src/fpga/kc705/xci/* for reference.

### Memory Interface Generator (MIG)
The MIG IP is the memory controller used for Xilinx designs and interfaces between the DDR and equihash design.  This module is instantiated in _equiphash_top_.  The Native (Application UI) is used for this design and settings below are specifically for the KC705 board.

* Search for "Memory Interface Generator (MIG 7 Series)" and double click to start configuring the IP
* Memory Interface Generator: Verify the FPGA part is correct
* MIG Output Options: "Create Design" 
* AXI4 Interface": Unhecked
* Pin Compatible FPGAs: Ensure the Target FPGA is correct
* Memory Selection: DDR3 SDRAM
* Clock Period: 2500ps (400MHz)
* Phy to Controller Clock Ratio: 4:1
* Memory Type: SODIMMs
* Memory Part: MT8JTF12864HZ-1G6
* Data Mask: Checked
* Input Period Clock: 5000ps (200MHz)
* RTT (nominal) - On Die Termination (ODT): RZQ/6
* System Clock: Differential
* Reference Clock: Use System Clock
* System Reset Polarity: ACTIVE HIGH
* Debug Signals for Memory Controller: OFF
* XADC Instantiaion: Disabled
* DCI Casecade: Checked
* Pin/Bank Selection Mode: Fixed Pin Out: Pre-existing pin out is known and fixed
* Read XDC/UCF: For the KC705 the pin out has been obtained from the example design and can be found in src/fpga/kc705/xdc
* Validate
* System & Reference clock have already been assigned based on the KC705 reference board
* Review Summary
* Accept memory model simulation generation
* Generate Out of Context per IP

**IMAGE wiki_mig_generate.png**

Please wait for the files to be generated and you can see the resultant files in the IP Source window of Project Manager

### XADC Temperature Sensor
The XADC Temperature Sensor is used to monitor the board's temperature and periodically send data across the UART to ensure the board is alive. 

Basic:
* Search for "XADC Wizard" and double click to start configuring the IP
* Interface Options: DRP
* Timing Mode: Continuous
* DCLK Frequency (MHz): 100
* ADC Conversion Rate (KSPS): 1000
* Acquisition Time (CLK): 4

ADC Setup:
* Channel Averaging: 16

Alarms:
* Use defaults

Please compare the summary to the following image to ensure the IP has been configured properly:

**IMAGE wiki_xadc_configuration.png**

* Generate Out of Context per IP

Please wait for the files to be generated and you can see the resultant files in the IP Source window of Project Manager

### UART FIFO
A FIFO is used to buffer the solution data due to the slower rate of the UART interface.  This also allows the equihash core to run at a different frequency then the UART interface itself.  If a single clock domain is used for the UART core and design, a "Common Clock Block RAM" may be used since no cross clock domain is required. The _comm_uart.comm_clk_frequency & baud_rate_ parameter in Hz & bps can be set before compile if a different input clock is used by modifying _equihash_top_.

* Search for "FIFO Generator (13.2)" and double click to start configuring the IP
* Component Name: uart_fifo

Basic:
* Interface Type: Native
* Fifo Implementation: Independent Clocks Block RAM
* Synchronization Stages: 2

Native Ports:
* Write Width: 32
* Write Depth: 1024
* Read Width: 32
* Output Registers: Checked
* Reset Pin: Unchecked

Please compare the summary to the following image to ensure the IP has been configured properly:

**IMAGE wiki_uart_fifo_summary.png**

* Generate Out of Context per IP

Please wait for the files to be generated and you can see the resultant files in the IP Source window of Project Manager

## Adding Source
The next step involves adding all of the RTL needed to finally compile the design. It is recommended that the user understand the general blocks below which can be found in the [Aion FPGA Architecture](https://github.com/aionnetwork/EpicAionFPGAMiner/blob/master/doc/arch/AION%20FPGA%20Architecture.pdf).  

From the Project Manager->Sources Window, right click to "Add Sources".  The files needed to compile the design are listed below.

* [blake2b (4 Files)](../../tree/master/src/rtl/blake2b)
* [collision (2 Files)](../../tree/master/src/rtl/collision)
* [equihash_state (2 Files)](../../tree/master/src/rtl/equihash_state)
* [equihash_top (1 File)](../../tree/master/src/rtl/equihash_top)
* [misc (2 Files)](../../tree/master/src/rtl/misc)
* [radix (2 Files)](../../tree/master/src/rtl/radix)
* [uart (3 Files)](../../tree/master/src/rtl/uart)
* [equihash.v](../../tree/master/src/rtl/equihash.v)
* [equihash_defines.v](../../tree/master/src/rtl/equihash_defines.v)

Upon completion, the Project Manager will refresh and ensure all modules are present and the design is ready for Synthesis.  Note that the 3 Xilinx IP (MIG, XADC, FIFO) must be generated in order for the design to elaborate correctly.

## Synthesis

### Debug Bus (ILA)

## Implementation

## Generate Bitstream

## Program & Debug 

>> Benchmark: 2sol / 250M with 12% resource occupied
