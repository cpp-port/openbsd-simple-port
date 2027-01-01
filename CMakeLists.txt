cmake_minimum_required(VERSION 3.16)
project(openbsd-simple-port)














if(USE_PORT_FREEIMAGE)
    add_subdirectory(imaging)
endif()
