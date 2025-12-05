We now present a guided example that details how to perform reachability analysis with TARZAN on a network of TA. Before proceeding, ensure that TARZAN and all its required dependencies have already been installed on your local machine.

## Network Forward Reachability

In the following example, we perform forward reachability on a train-gate-controller network.

As in the previous example, the `CMakeLists.txt` file is defined as follows:
```cmake
cmake_minimum_required(VERSION 3.31)
project(newTARZANProject)
set(CMAKE_CXX_STANDARD 20)

add_executable(newTARZANProject main.cpp)

# If you do not have Abseil conflicts, you can remove those lines.
set(ANACONDA_PATH "/opt/anaconda3" CACHE PATH "Path to Anaconda installation to ignore.")
if(ANACONDA_PATH)
    set(CMAKE_IGNORE_PATH "${ANACONDA_PATH}")
    message(STATUS "Ignoring Anaconda path: ${ANACONDA_PATH}")
endif()

# It is recommended to enable compiler optimizations for better performance.
if (CMAKE_CXX_COMPILER_ID MATCHES "Clang" OR CMAKE_CXX_COMPILER_ID MATCHES "AppleClang" OR CMAKE_CXX_COMPILER_ID MATCHES "GNU")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -O3")
    message(STATUS "O3 Optimization enabled.")
endif ()

find_package(TARZAN REQUIRED)
target_link_libraries(newTARZANProject PRIVATE TARZAN::TARZAN)
```