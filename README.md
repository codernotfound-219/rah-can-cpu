# Vaaman CAN Client

A multithreaded C client running on the Vicharak Vaaman ARM CPU. This software acts as the bridge between the high-level application logic and the FPGA-based CAN controller via the proprietary RAH protocol. 

## Architecture 

The RAH protocol uses blocking functions (`rah_read` and `rah_write`). To prevent the CPU from hanging while waiting for incoming CAN traffic, this client implements an asynchronous, thread-safe architecture using POSIX threads (`pthreads`).

* **Listener Thread:** A dedicated background thread stuck in an infinite loop polling `rah_read`. When a message arrives, it locks a mutex, pushes the data to a shared queue, and unlocks.
* **Main/Write Thread:** Handles standard operations and outgoing messages. It calls `rah_write` on demand and reads from the shared queue without blocking the main execution loop.
* **Mock Environment:** To allow for local development on macOS/Linux without needing physical access to the Vaaman board, the codebase includes a mock implementation of the RAH library (`mock_rah.c`).

## Project Structure

```text
vaaman-can-client/
├── CMakeLists.txt        # Build targets for local testing
├── include/              
│   ├── mock_rah.h        # Fake RAH definitions for local testing
│   ├── thread_queue.h    # Mutex and shared buffer logic
│   └── can_wrapper.h     # High-level API for the main program
├── src/                  
│   ├── main.c            # Entry point and thread spawner
│   ├── mock_rah.c        # Simulated blocking delays and dummy data
│   ├── thread_queue.c    # Thread-safe queue implementation
│   └── can_wrapper.c     # CAN formatting and logic
└── build/                # Compiled object files and binaries (git-ignored)
