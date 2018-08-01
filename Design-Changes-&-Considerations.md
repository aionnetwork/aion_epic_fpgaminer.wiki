# Design Changes & Considerations

## blake2b_core
The blake2b core is not written in a synthesizable friendly manner and a new implementation is running through verification.  This will be added shortly and ideally a fully unrolled, fully pipelined implementation should be used to reduce the amount of time generation hash data in Stage 0.

## mem_gasket
The memory gasket is currently purely combinational and heavily relies on the app_rdy/app_wdf_rdy signals to allow requests to go through.  Ideally a large FIFO should be used to push and pop all requests to the Xilinx Native interface thus simplifying downstream logic and maximizing bandwidth.  Due to the nature of equihash_state machine, only 1 module can access memory at a time (blake2b, radix, collision) hence no arbitration is needed.

Moving to an AXI memory interface would allow simpler integration of multiple cores.

## Debit/Credit
Debit/Credit counters were added to all modules that require reading of memory (radix & collision modules) with the current value set to 1 outstanding request.  This makes debugging much easier but is highly inefficient when it comes to bandwidth utilization.  The radix module can process 1 read per clock hence no back pressure is necessary.  The collision module has a stream_buffer to hide latency and uses a watermark to ensure the collision_store detection logic has work to process.  

The Xilinx Native interface for writes contains a FIFO and multiple cores should not be able to saturate this buffer hence keeping track of outstanding writes is not warranted.

## Work buffering
Using the equihash_state_done output of _equihash.v_ we can send a UART packet to notify that a job has been completed.  Knowing this we can create multiple input buffers to queue up jobs.  This change would need to modify the equihash_state machine to check for outstanding work as well as modifying the UART to send a notification packet.

