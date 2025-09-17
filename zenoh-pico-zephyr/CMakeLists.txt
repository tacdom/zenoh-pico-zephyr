cmake_minimum_required(VERSION 3.22.1)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})

project(zenoh_hello_world)

target_sources(app
    PRIVATE
    src/main.c
)
