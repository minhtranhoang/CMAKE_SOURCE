cmake_minimum_required(VERSION 3.20)

# set(CMAKE_C_STANDARD 99)
# set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

project(main)

add_subdirectory(docs)
add_subdirectory(main)

# add_executable(${EXEC_NAME} ${SOURCES} ${HEADERS})
# target_include_directories(${EXEC_NAME} PRIVATE ${CMAKE_SOURCE_DIR}/src)
# target_link_libraries(${EXEC_NAME} PRIVATE ${CMAKE_SOURCE_DIR}/src/libslotrun.a)
# target_compile_options(${EXEC_NAME} PRIVATE
#     -Wimplicit-function-declaration -Wall -Wextra -pedantic -pthread)


