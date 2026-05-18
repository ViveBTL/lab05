enable_testing()

add_subdirectory(${CMAKE_SOURCE_DIR}/third-party/gtest gtest_build)
include_directories(${gtest_SOURCE_DIR}/include ${gtest_SOURCE_DIR})
include_directories(${CMAKE_SOURCE_DIR}/include)

add_executable(check test1.cpp)
link_directories(${CMAKE_BINARY_DIR})
target_link_libraries(check gtest gtest_main pthread print)

add_test(NAME check COMMAND check)
