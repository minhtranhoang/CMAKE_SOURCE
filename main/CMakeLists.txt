cmake_minimum_required(VERSION 3.20)

set(SRCS main.cpp)
set(INCLUDES ${CMAKE_CURRENT_SOURCE_DIR})

message("Build ${CMAKE_PROJECT_NAME}")
add_executable(${CMAKE_PROJECT_NAME} ${SRCS})