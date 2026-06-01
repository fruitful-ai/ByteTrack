# Library-only CMake for embedding the ByteTrack C++ tracker.
#
# Replaces upstream's demo executable (which globbed src/*.cpp — including
# the bytetrack.cpp sample main — and linked TensorRT/CUDA). This target
# builds ONLY the tracker sources and exposes the public headers, so a
# parent project can embed it directly:
#
#     add_subdirectory(path/to/deploy/TensorRT/cpp bytetrack)
#     target_link_libraries(my_lib PUBLIC bytetrack)
#
# Dependencies: OpenCV (cv::Rect/Scalar in the tracker) and Eigen3 (the
# Kalman filter). No TensorRT/CUDA — those belong to the demo, not the lib.

cmake_minimum_required(VERSION 3.16)
project(bytetrack CXX)

find_package(OpenCV REQUIRED)
find_package(Eigen3 REQUIRED NO_MODULE)

add_library(bytetrack STATIC
    src/BYTETracker.cpp
    src/STrack.cpp
    src/kalmanFilter.cpp
    src/lapjv.cpp
    src/utils.cpp
)

target_include_directories(bytetrack PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${OpenCV_INCLUDE_DIRS}
)

target_link_libraries(bytetrack PUBLIC ${OpenCV_LIBS} Eigen3::Eigen)

target_compile_features(bytetrack PUBLIC cxx_std_17)
