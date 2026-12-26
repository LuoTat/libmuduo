cmake_minimum_required(VERSION 4.5.2)

project(libmuduo VERSION 1.0.0)

add_library(libmuduo STATIC)
add_library(LTT::libmuduo ALIAS libmuduo)
target_compile_features(libmuduo PUBLIC cxx_std_26)
target_sources(libmuduo
    PUBLIC
    FILE_SET public_modules TYPE CXX_MODULES FILES
    include/muduo.cxxm
    include/buffer.cxxm
    include/eventloop.cxxm
    include/logger.cxxm
    include/sock_addr.cxxm
    include/tcp_connection.cxxm
    include/tcp_server.cxxm
    include/timestamp.cxxm
    PRIVATE
    FILE_SET internal_modules TYPE CXX_MODULES FILES
    src/acceptor.cxxm
    src/acceptor.cxx
    src/buffer.cxx
    src/channel.cxxm
    src/channel.cxx
    src/epoll.cxxm
    src/epoll.cxx
    src/eventloop_thread.cxxm
    src/eventloop_thread.cxx
    src/eventloop_threadpool.cxxm
    src/eventloop_threadpool.cxx
    src/eventloop.cxx
    src/logger.cxx
    src/sock_addr.cxx
    src/socket.cxxm
    src/socket.cxx
    src/tcp_connection.cxx
    src/tcp_server.cxx
    src/timestamp.cxx
)

add_subdirectory(test)
