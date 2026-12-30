cmake_minimum_required(VERSION 3.15)

if(NOT DEFINED CMAKE_BUILD_TYPE)
  set(CMAKE_BUILD_TYPE "Debug" CACHE STRING "")
endif()

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")
set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/lib")

project(Chip8 LANGUAGES CXX)

include(FetchContent)

FetchContent_Declare(SDL3
    GIT_REPOSITORY https://github.com/libsdl-org/SDL.git
    GIT_TAG release-3.2.30
    GIT_SHALLOW YES
    FIND_PACKAGE_ARGS 3.2 QUIET CONFIG
)

FetchContent_MakeAvailable(SDL3)

add_executable(Chip8 src/chip8.cpp)

target_compile_features(Chip8 PUBLIC cxx_std_17)
set_property(TARGET Chip8 PROPERTY CXX_EXTENSIONS OFF)

if(MSVC)
  target_compile_options(Chip8 PRIVATE /W4)
elseif(CMAKE_CXX_COMPILER_ID STREQUAL "GNU|Clang")
  target_compile_options(Chip8 PRIVATE -Wall -Wextra -Wpedantic)
endif()

target_link_libraries(Chip8 PUBLIC SDL3::SDL3)
