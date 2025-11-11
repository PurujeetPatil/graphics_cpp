cmake_minimum_required(VERSION 3.6)

project(opengl)

add_subdirectory(main)
add_subdirectory(logger)

# target_include_directories(main PRIVATE libs/glfw/include)

set_property(DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR} PROPERTY VS_STARTUP_PROJECT main)

# GLFW
add_library(glfw STATIC IMPORTED GLOBAL)

message(STATUS "${PROJECT_SOURCE_DIR}/libs/glfw/lib/glfw3.lib")
set_target_properties(glfw PROPERTIES
  IMPORTED_LOCATION ${PROJECT_SOURCE_DIR}/libs/glfw/lib/glfw3.lib
  INTERFACE_INCLUDE_DIRECTORIES ${PROJECT_SOURCE_DIR}/libs/glfw/include
)

add_library(glad STATIC ${PROJECT_SOURCE_DIR}/libs/glad/src/gl.c GLOBAL)

target_include_directories(glad
  PUBLIC
    ${PROJECT_SOURCE_DIR}/libs/glad/include
)

set_target_properties(glad PROPERTIES LINKER_LANGUAGE C)