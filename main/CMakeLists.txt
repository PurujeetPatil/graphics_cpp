cmake_minimum_required(VERSION 3.6)

project(opengl)

add_executable(main)

target_link_libraries(main
	logger glfw glad
)

target_sources(main
	PRIVATE
		main.cpp
)