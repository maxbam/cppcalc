cmake_minimum_required(VERSION 3.14)

# 1. Project Metadata
project(cppcalc VERSION 0.1.0 LANGUAGES CXX)

# 2. Enforce C++17
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED True)

# 3. Define the Library
add_library(calculator_lib src/logic.cpp include/calculator/logic.hpp)
target_include_directories(calculator_lib PUBLIC include)

# 4. Define the Executable
add_executable(cppcalc src/main.cpp)
target_link_libraries(cppcalc PRIVATE calculator_lib)

# 5. Setup Testing (GoogleTest)
# We use FetchContent to download GoogleTest automatically
include(FetchContent)
FetchContent_Declare(
    googletest
    URL https://github.com/google/googletest/archive/refs/tags/v1.14.0.zip
)
FetchContent_MakeAvailable(googletest)

# 6. Register Tests
enable_testing()
add_subdirectory(tests)

