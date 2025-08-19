cmake_minimum_required(VERSION 3.16)
project(project_a C)

set(CMAKE_C_STANDARD 23)

add_subdirectory(external/raylib)

add_executable(${PROJECT_NAME} main.c)

target_link_libraries(${PROJECT_NAME} PRIVATE raylib)
