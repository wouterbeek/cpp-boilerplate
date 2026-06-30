cmake_minimum_required(VERSION 4.3.4)
project(cpp-boilerplate
  DESCRIPTION "A very simple boilerplate for cross-OS C++ compilation with dependency management."
  HOMEPAGE_URL https://github.com/wouterbeek/cpp-boilerplate
  LANGUAGES CXX
  VERSION 0.1.0
)

set(cppVersion 23)
set(CXX_EXTENSIONS OFF)
set(CXX_STANDARD ${cppVersion})
set(CXX_STANDARD_REQUIRED ON)

add_library(base INTERFACE)
add_library(${PROJECT_NAME}::base ALIAS base)
target_compile_features(base INTERFACE cxx_std_${cppVersion})

find_package(fmt REQUIRED)

add_executable(main)
target_link_libraries(main PRIVATE fmt::fmt ${PROJECT_NAME}::base)
target_sources(main PRIVATE src/main.cpp)
