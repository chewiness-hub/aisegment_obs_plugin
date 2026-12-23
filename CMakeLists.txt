cmake_minimum_required(VERSION 3.28...3.30)

include("${CMAKE_CURRENT_SOURCE_DIR}/cmake/common/bootstrap.cmake" NO_POLICY_SCOPE)

project(${_name} VERSION ${_version})

option(ENABLE_FRONTEND_API "Use obs-frontend-api for UI functionality" OFF)
option(ENABLE_QT "Use Qt functionality" OFF)

include(compilerconfig)
include(defaults)
include(helpers)

if(NOT DEFINED OPENCV_DIR)
  set(OPENCV_DIR "${CMAKE_CURRENT_SOURCE_DIR}/opencv/build")
endif()

add_library(${CMAKE_PROJECT_NAME} MODULE)

find_package(libobs REQUIRED)
target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE OBS::libobs)

target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/3rd/lh320_windows_1.2.2/include"
  "${OPENCV_DIR}/include"
)

target_sources(${CMAKE_PROJECT_NAME} PRIVATE
  src/wxsegobs.cpp
  src/plugin-main.cpp
  src/plugin-macros.generated.h
)

if(MSVC)
  target_compile_options(${CMAKE_PROJECT_NAME} PRIVATE /std:c++latest /MP /wd4996)
endif()

target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE
  "${CMAKE_CURRENT_SOURCE_DIR}/3rd/lh320_windows_1.2.2/lib/x64/wx_video_seg.lib"
  "${OPENCV_DIR}/x64/vc15/lib/opencv_world454.lib"
)

set_target_properties_plugin(${CMAKE_PROJECT_NAME} PROPERTIES OUTPUT_NAME ${_name})
