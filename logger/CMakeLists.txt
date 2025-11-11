cmake_minimum_required(VERSION 3.6)

project(opengl)

add_library(logger)

target_sources(logger
    PRIVATE
        logger.cpp
    PUBLIC
        FILE_SET HEADERS
        BASE_DIRS
            include
        FILES
            include/logger.h
)
