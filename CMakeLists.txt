cmake_minimum_required(VERSION 3.13)

set(CORALMICRO_DIR "${CMAKE_CURRENT_LIST_DIR}/../coralmicro"
    CACHE PATH "Path to the coralmicro repository")

# Toolchain must be set before project() call.
if (NOT DEFINED CMAKE_TOOLCHAIN_FILE)
    set(CMAKE_TOOLCHAIN_FILE
        "${CORALMICRO_DIR}/cmake/toolchain-arm-none-eabi-gcc.cmake")
endif()

project(coralmicro-app)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

include_directories("${CORALMICRO_DIR}")
add_subdirectory("${CORALMICRO_DIR}" coralmicro)

add_subdirectory(src)
