# Standalone build for the NVIDIA Surround toggle helper CLI.
# This project is intentionally independent of the Sunshine build; it only reuses the NVAPI
# headers vendored in the Sunshine repo. Build it from an MSYS2 UCRT64 shell:
#
#   cd contrib/nvidia-surround-toggle
#   cmake -B build -G Ninja -S .
#   ninja -C build
#
# Produces build/nvidia-surround-toggle.exe.
cmake_minimum_required(VERSION 3.20)
project(nvidia-surround-toggle CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

if(NOT WIN32)
    message(FATAL_ERROR "nvidia-surround-toggle is Windows + NVIDIA only.")
endif()

# Reuse the NVAPI headers that the Sunshine build downloads through CPM; override with -DNVAPI_DIR=...
set(NVAPI_DIR ""
        CACHE PATH "Directory containing nvapi.h and nvapi_interface.h")
set(NVAPI_HEADER_DIR "${NVAPI_DIR}")
if(NOT NVAPI_HEADER_DIR)
    file(GLOB NVAPI_HEADER_CANDIDATES
            "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake-build-*/_deps/nvapi-src"
            "${CMAKE_CURRENT_SOURCE_DIR}/../../build/_deps/nvapi-src"
            "${CMAKE_CURRENT_SOURCE_DIR}/../../third-party/nvapi")
    foreach(candidate IN LISTS NVAPI_HEADER_CANDIDATES)
        if(EXISTS "${candidate}/nvapi.h")
            set(NVAPI_HEADER_DIR "${candidate}")
            break()
        endif()
    endforeach()
endif()
if(NOT NVAPI_HEADER_DIR OR NOT EXISTS "${NVAPI_HEADER_DIR}/nvapi.h")
    message(FATAL_ERROR
            "nvapi.h not found. Configure Sunshine once (CMake downloads NVAPI through CPM into "
            "<build>/_deps/nvapi-src), or pass -DNVAPI_DIR=<path to NVAPI headers>.")
endif()
message(STATUS "Using NVAPI headers from '${NVAPI_HEADER_DIR}'")

add_executable(nvidia-surround-toggle
        main.cpp
        nvapi_loader.cpp)

target_include_directories(nvidia-surround-toggle SYSTEM PRIVATE "${NVAPI_HEADER_DIR}")

# NVAPI is loaded dynamically from nvapi64.dll at runtime (see nvapi_loader.cpp), so no NVAPI
# import library is linked. Only standard Win32 libraries (already default) are required.
