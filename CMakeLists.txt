cmake_minimum_required(VERSION 4.5.2)

set(CMAKE_CXX_FLAGS "-stdlib=libc++ -fexperimental-library")
project(libmuduo LANGUAGES CXX)

if(CMAKE_CXX_COMPILER_ID STREQUAL "Clang")
    # 工具链文件中
    string(APPEND CMAKE_CXX_FLAGS_RELEASE " -U_FORTIFY_SOURCE -D_FORTIFY_SOURCE=0")
endif()

add_library(libmuduo STATIC)
target_compile_features(libmuduo PUBLIC cxx_std_26)
target_compile_options(libmuduo PRIVATE -Wall -Wextra -Werror)
target_sources(libmuduo
    PUBLIC
    FILE_SET CXX_MODULES FILES
    muduo.cxxm
    acceptor.cxxm
    acceptor.cxx
    buffer.cxxm
    buffer.cxx
    channel.cxxm
    channel.cxx
    epoll.cxxm
    epoll.cxx
    eventloop_thread.cxxm
    eventloop_thread.cxx
    eventloop_threadpool.cxxm
    eventloop_threadpool.cxx
    eventloop.cxxm
    eventloop.cxx
    logger.cxxm
    logger.cxx
    sock_addr.cxxm
    sock_addr.cxx
    socket.cxxm
    socket.cxx
    tcp_connection.cxxm
    tcp_connection.cxx
    tcp_server.cxxm
    tcp_server.cxx
    timestamp.cxxm
    timestamp.cxx
)

add_executable(main main.cxx)
target_compile_options(main PRIVATE -Wall -Wextra -Werror)
target_link_libraries( main PRIVATE libmuduo)
