cmake_minimum_required(VERSION 3.31)
project(openGLCMake)

set(CMAKE_CXX_STANDARD 20)


# --- OPTIONAL: Speed up build ---
# These lines stop GLFW from building its own tests, docs, and examples.
# You only need the library itself.
set(GLFW_BUILD_DOCS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_TESTS OFF CACHE BOOL "" FORCE)
set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
# --------------------------------

# 1. Add GLFW as a sub-project
# This reads the CMakeLists.txt inside the glfw folder and builds it.
add_subdirectory(lib/glfw-3.4)

add_executable(MyApp src/main.cpp src/glad.c)

target_include_directories(MyApp PRIVATE include)
# 2. Link the library
# The target name created by add_subdirectory is simply "glfw"
target_link_libraries(MyApp PRIVATE glfw)

# Note: You do NOT need to manually link Cocoa/IOKit here.
# The 'glfw' target handles that automatically on macOS.