For 8 bit:

cmake -S . -B build
cmake --build build


For 4 bit:

cmake -S . -B build -DZSTD_ENABLE_4BIT=ON
cmake --build build
