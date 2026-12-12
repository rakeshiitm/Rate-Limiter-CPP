cmake_minimum_required(VERSION 3.14)
project(ratelimiter LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(NOT CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE Release)
endif()

option(RL_SANITIZE_THREAD "Build with ThreadSanitizer" OFF)
option(RL_SANITIZE_ADDRESS "Build with AddressSanitizer and UBSan" OFF)

find_package(Threads REQUIRED)

add_library(ratelimiter INTERFACE)
target_include_directories(ratelimiter INTERFACE include)
target_link_libraries(ratelimiter INTERFACE Threads::Threads)
target_compile_options(ratelimiter INTERFACE -Wall -Wextra -Wpedantic)

if(RL_SANITIZE_THREAD)
  target_compile_options(ratelimiter INTERFACE -fsanitize=thread -g -O1)
  target_link_options(ratelimiter INTERFACE -fsanitize=thread)
endif()
if(RL_SANITIZE_ADDRESS)
  target_compile_options(ratelimiter INTERFACE -fsanitize=address,undefined -g -O1)
  target_link_options(ratelimiter INTERFACE -fsanitize=address,undefined)
endif()

add_executable(tests tests/test_main.cpp)
target_link_libraries(tests PRIVATE ratelimiter)

add_executable(bench bench/bench.cpp)
target_link_libraries(bench PRIVATE ratelimiter)

enable_testing()
add_test(NAME ratelimiter_tests COMMAND tests)
