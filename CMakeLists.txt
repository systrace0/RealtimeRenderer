cmake_minimum_required(VERSION 3.25)

project(RealtimeRenderer LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

option(ENABLE_SANITIZERS "Build with AddressSanitizer and UBSan" OFF)
if(ENABLE_SANITIZERS)
    # Set before any target, so GLFW and GLAD are built the same way.
    # ASan on Windows does not work with the debug C runtime.
    set(CMAKE_MSVC_RUNTIME_LIBRARY MultiThreadedDLL)
    add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
    add_link_options(-fsanitize=address,undefined)
endif()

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

target_compile_options(RealtimeRenderer PRIVATE -Wall -Wextra -Wpedantic -Wshadow)

if(ENABLE_SANITIZERS)
    # Put the ASan runtime DLL next to the .exe so it can start from anywhere.
    execute_process(
        COMMAND ${CMAKE_CXX_COMPILER} -print-resource-dir
        OUTPUT_VARIABLE CLANG_RESOURCE_DIR
        OUTPUT_STRIP_TRAILING_WHITESPACE
    )
    add_custom_command(TARGET RealtimeRenderer POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            "${CLANG_RESOURCE_DIR}/lib/windows/clang_rt.asan_dynamic-x86_64.dll"
            $<TARGET_FILE_DIR:RealtimeRenderer>
    )
endif()
