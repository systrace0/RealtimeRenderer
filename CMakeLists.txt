cmake_minimum_required(VERSION 3.25)

project(RealtimeRenderer LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)

set(GLFW_BUILD_DOCS OFF)
set(GLFW_BUILD_TESTS OFF)
set(GLFW_BUILD_EXAMPLES OFF)
set(GLFW_INSTALL OFF)

FetchContent_Declare(glfw
    URL https://github.com/glfw/glfw/releases/download/3.5.1/glfw-3.5.1.zip
    DOWNLOAD_EXTRACT_TIMESTAMP TRUE
    SYSTEM # keep our warning level off third-party headers
)
FetchContent_MakeAvailable(glfw)

add_library(glad STATIC vendor/glad/src/gl.c)
target_include_directories(glad SYSTEM PUBLIC vendor/glad/include)

add_executable(RealtimeRenderer src/main.cpp)
target_link_libraries(RealtimeRenderer PRIVATE glfw glad)

if(MSVC)
    target_compile_options(RealtimeRenderer PRIVATE /W4 /permissive-)
endif()

set_property(DIRECTORY PROPERTY VS_STARTUP_PROJECT RealtimeRenderer)
