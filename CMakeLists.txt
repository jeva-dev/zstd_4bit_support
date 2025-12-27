cmake_minimum_required(VERSION 3.16)

# Project name and language
project(my_project
    VERSION 1.0
    DESCRIPTION "Sample C/C++ Project"
    LANGUAGES C CXX
)

# ===============================
# 4-bit ZSTD build option
# ===============================
option(ZSTD_ENABLE_4BIT "Enable 4-bit entropy coding (nibble-based)" OFF)

if (ZSTD_ENABLE_4BIT)
    message(STATUS "ZSTD 4-bit entropy mode: ENABLED")
    add_compile_definitions(ZSTD_4BIT_ENABLED=1)
else()
    message(STATUS "ZSTD 4-bit entropy mode: DISABLED")
    add_compile_definitions(ZSTD_4BIT_ENABLED=0)
endif()

# ===============================
# (Optional) Common compile flags
# ===============================
set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
