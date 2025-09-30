cmake_minimum_required(VERSION 3.30)

project(template-cpp VERSION 1.0.0 LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(template-cpp src/main.cpp)

# Set warning flags based on compiler
if(MSVC)
    # MSVC: Enable all warnings and treat warnings as errors
    target_compile_options(template-cpp PRIVATE /Wall /WX)
elseif(CMAKE_CXX_COMPILER_ID STREQUAL "Clang")
    # Clang: Enable all warnings and treat warnings as errors
    target_compile_options(template-cpp PRIVATE -Wall -Wextra -Werror)
endif()
