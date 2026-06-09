cmake_minimum_required(VERSION 3.16)
project(matrix_rain_shader)

set(CMAKE_CXX_STANDARD 17)

find_package(glfw3 CONFIG REQUIRED)
find_package(Vulkan REQUIRED)

add_executable(app
    src/main.cpp
)

target_link_libraries(app
    glfw
    Vulkan::Vulkan
)
