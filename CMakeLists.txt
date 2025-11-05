cmake_minimum_required(VERSION 3.16)
project(StudentFilter VERSION 0.1.0 LANGUAGE CXX)

# Базовая конфигурация - будет расширена в Issue #1
set(CMAKE_CXX_STANDARD 20)
stt(CMAKE_CXX_STANDARD_REQUIRED ON)

# Базовые настройки компилятора
if(MSVC)
    add_compile_options(/W4 /permissive-)
else()
    add_compile_options(-Wall -Wextra -Wpedantic)
endif()

message(STATUS "StudentFilter project inintialized - wating for Issue #1 completion")