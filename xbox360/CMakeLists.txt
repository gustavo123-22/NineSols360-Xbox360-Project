# Scaffold only. Requires a real Xbox 360 toolchain file and platform libraries.
cmake_minimum_required(VERSION 3.20)
project(NineSols360Scaffold LANGUAGES C CXX)

if(NOT CMAKE_TOOLCHAIN_FILE)
    message(FATAL_ERROR
        "Configure a verified Xbox 360 toolchain file. This scaffold does not guess XDK/XSDK paths.")
endif()

add_executable(ninesols360
    src/main.cpp
)

target_compile_features(ninesols360 PRIVATE cxx_std_11)

# A successful generic CMake link is NOT proof that the output is a valid Xbox 360 XEX.
# The final XEX packaging step must follow the exact toolchain's documented procedure.
