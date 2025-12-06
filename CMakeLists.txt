cmake_minimum_required(VERSION 3.10)
project(GC C)

set(CMAKE_C_STANDARD 99)
set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -Wall -Wextra")

include_directories(src headers test)

file(GLOB SOURCE_FILES "src/*.c")
file(GLOB TEST_SOURCES "test/*.c")

enable_testing()

foreach(test_src ${TEST_SOURCES})
    get_filename_component(test_name ${test_src} NAME_WE)

    add_executable(${test_name}
        ${test_src}
        ${SOURCE_FILES}
        test/unity/unity.c        # add Unity implementation to each test executable
    )

    add_test(NAME ${test_name} COMMAND ${test_name})
endforeach()
