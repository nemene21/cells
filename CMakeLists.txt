cmake_minimum_required(VERSION 3.16)
project(App LANGUAGES C)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

find_package(raylib REQUIRED)

#[[ Shared ]]
file(GLOB_RECURSE SHARED_SOURCES "shared/*.c")
add_library(shared OBJECT ${SHARED_SOURCES})
target_include_directories(shared PUBLIC "shared/" "include/")

#[[ Client ]]
file(GLOB_RECURSE CLIENT_SOURCES "client/*.c")
add_executable(Client ${CLIENT_SOURCES} $<TARGET_OBJECTS:shared>)

target_include_directories(Client PRIVATE "client/")
target_link_libraries(Client PRIVATE raylib shared)

target_compile_options(Client PRIVATE -Wall -Wextra -O2 -g)

#[[ Server ]]
file(GLOB_RECURSE SERVER_SOURCES "server/*.c")
add_executable(Server ${SERVER_SOURCES} $<TARGET_OBJECTS:shared>)

target_include_directories(Server PRIVATE "server/")
target_link_libraries(Server PRIVATE shared)

target_compile_options(Server PRIVATE -Wall -Wextra -O2 -g)
