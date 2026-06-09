cmake_minimum_required(VERSION 3.10)
project(vaaman_can_client C)

# Set standard C flags
set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)

# Find the threads library (required for pthreads on Mac/Linux)
find_package(Threads REQUIRED)

# Include directories
include_directories(include)

# Define our source files (Hardcoded to use the mock for now)
set(SOURCES 
    src/main.c
    src/mock_rah.c
    src/thread_queue.c
    src/can_wrapper.c
)

# Build the executable
add_executable(can_client ${SOURCES})

# Link the pthreads library
target_link_libraries(can_client PRIVATE Threads::Threads)
