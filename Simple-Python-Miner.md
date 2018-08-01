# Simple Python Miner

A stratum enabled simple python miner which drives serial the serial communication port with header&nonce data while waiting to receive the solution pairs. A difficulty check is added here instead of on the FPGA for easier debug.

Please read the below for more details on the protocol:

[AION Stratum Protocol](https://github.com/aionnetwork/aion_miner/wiki/Aion-Stratum-Protocol)

## Stratum Address
The script requires a AION stratum pool defined at the command line below.

``
-o stratum+tcp://<IP>:<PORT>
``

[AION Pool Stats](https://miningpoolstats.stream/aion)

## COM Port
The serial interface code was added to the script and an infinite while added in the end that constantly checks for temperature readings and solutions.

The following serial helper functions were added:
* open_device(PORT)
* send_message(MESSAGE)
* read_message(MESSAGE)

Modify the code to the appropriate COM Port for your FPGA.  Note if you have changed the clocks, the baudrate can be changed here as well.  In future releases we will make these arguments.
``
ePIC_COM_PORT = "COM1"
``
## Difficulty Calculation
To be added along with job submission

## Example
``
python aion_epic_fpgaminer.py -o stratum+tcp://99.255.106.25:3333 
-u 0xa000000000000000000000000000000000000000000000000000000000000000 -P
``
## Referenced Code
* [NightMiner](https://github.com/ricmoo/nightminer)
