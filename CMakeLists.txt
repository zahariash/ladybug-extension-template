# Builds a Ladybug extension in its own repository, outside of
# LadybugDB/extensions. Ladybug is taken from the `ladybug/` submodule
# (`git submodule update --init ladybug`); use another checkout with
# -DLADYBUG_SOURCE_DIR=<path>.
cmake_minimum_required(VERSION 3.15)

project(ladybug_extension_template VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED TRUE)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
# Executables that dlopen() extensions (the test harness below, and the
# Ladybug shell / language bindings) must export the Ladybug symbols the
# extension resolves against at load time. This mirrors the setting in
# Ladybug's root CMakeLists.txt.
set(CMAKE_ENABLE_EXPORTS TRUE)

set(LADYBUG_SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/ladybug"
    CACHE PATH "Path to a LadybugDB/ladybug checkout")
if(NOT EXISTS "${LADYBUG_SOURCE_DIR}/CMakeLists.txt")
    message(FATAL_ERROR
        "Ladybug sources not found at '${LADYBUG_SOURCE_DIR}'.\n"
        "Run 'git submodule update --init ladybug' in this directory, "
        "or pass -DLADYBUG_SOURCE_DIR=<path-to-a-ladybug-checkout>.")
endif()
# Keep the engine build minimal: the shell and language bindings are
# not needed to build or test a loadable extension.
set(BUILD_SHELL FALSE CACHE BOOL "" FORCE)
set(BUILD_SINGLE_FILE_HEADER FALSE CACHE BOOL "" FORCE)
set(BUILD_TESTS FALSE CACHE BOOL "" FORCE)
set(BUILD_EXAMPLES FALSE CACHE BOOL "" FORCE)
set(BUILD_BENCHMARK FALSE CACHE BOOL "" FORCE)
add_subdirectory("${LADYBUG_SOURCE_DIR}" "${CMAKE_BINARY_DIR}/ladybug")

# ---------------------------------------------------------------------------
# The extension itself: a shared library named libhello.lbug_extension,
# loaded at runtime with LOAD EXTENSION '<path>'.
# On Linux/macOS it intentionally does not link liblbug: its Ladybug
# symbols are resolved from the host process that loads it (the same
# convention the official extensions in LadybugDB/extensions follow).
# On Windows there is no dynamic lookup, so link the static library.
# ---------------------------------------------------------------------------
add_library(hello_extension SHARED
    src/hello_extension.cpp
    src/hello_function.cpp
)
target_include_directories(hello_extension PRIVATE
    src/include
    "${LADYBUG_SOURCE_DIR}/src/include"
    "${CMAKE_BINARY_DIR}/ladybug/src/include"
)
set_target_properties(hello_extension PROPERTIES
    OUTPUT_NAME hello
    PREFIX "lib"
    SUFFIX ".lbug_extension"
    CXX_VISIBILITY_PRESET default
)
if(APPLE)
    set_target_properties(hello_extension PROPERTIES
        LINK_FLAGS "-undefined dynamic_lookup")
endif()
if(WIN32)
    target_link_libraries(hello_extension PRIVATE lbug)
endif()
# Ladybug's headers depend on its compile definitions.
get_directory_property(LADYBUG_DEFINITIONS
    DIRECTORY "${LADYBUG_SOURCE_DIR}" COMPILE_DEFINITIONS)
target_compile_definitions(hello_extension PRIVATE ${LADYBUG_DEFINITIONS})

# ---------------------------------------------------------------------------
# Smoke test: loads the extension into a fresh in-memory database and
# calls the example function. Run with `make test` or `ctest`.
# ---------------------------------------------------------------------------
enable_testing()
add_executable(hello_extension_test test/hello_test.cpp)
target_link_libraries(hello_extension_test PRIVATE lbug_shared)
target_compile_definitions(hello_extension_test PRIVATE ${LADYBUG_DEFINITIONS})
add_dependencies(hello_extension_test hello_extension)
if(WIN32)
    # Windows looks for DLLs next to the executable.
    add_custom_command(TARGET hello_extension_test POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
            $<TARGET_FILE:lbug_shared> $<TARGET_FILE_DIR:hello_extension_test>)
endif()
add_test(NAME hello_extension_test
    COMMAND hello_extension_test $<TARGET_FILE:hello_extension>)
set_tests_properties(hello_extension_test PROPERTIES TIMEOUT 120)
