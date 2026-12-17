# Copyright 2026 by Frobenius Norm LLC 2026-12-14
# The Zephyr application: this package's src/, linked against the prebuilt liblamblisp.a.  data/ is
# packed into the firmware's filesystem seed on every configure, so an edit to data/ reaches the
# board with the next build and flash.
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(lamblisp)
execute_process(COMMAND ${PYTHON_EXECUTABLE} ${CMAKE_CURRENT_SOURCE_DIR}/../tools/fs_seed_pack.py
                        ${CMAKE_CURRENT_SOURCE_DIR}/../data ${CMAKE_CURRENT_SOURCE_DIR}/generated/ll_fs_seed.inc
                RESULT_VARIABLE LL_SEED_RC)
if(NOT LL_SEED_RC EQUAL 0)
  message(FATAL_ERROR "could not pack data/ into the firmware's filesystem seed")
endif()
set_property(DIRECTORY APPEND PROPERTY CMAKE_CONFIGURE_DEPENDS ${CMAKE_CURRENT_SOURCE_DIR}/../data)
file(GLOB LL_SRC ${CMAKE_CURRENT_SOURCE_DIR}/../src/*.cpp ${CMAKE_CURRENT_SOURCE_DIR}/../src/*.c)
target_sources(app PRIVATE ${LL_SRC})
target_link_libraries(app PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/../liblamblisp.a)
