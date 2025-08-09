cmake_minimum_required(VERSION 3.0...4.0)
project(cello
    LANGUAGES C
)

include(GNUInstallDirs)

add_executable(cello main.c)

install(TARGETS cello)

enable_testing()
add_test(NAME sanity
    COMMAND cello
)
set_tests_properties(sanity PROPERTIES
    PASS_REGULAR_EXPRESSION "^Hello, World!\n$"
)
