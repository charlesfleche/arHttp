cmake_minimum_required(VERSION 3.14)

project(arHttp)

set(PXR_CONFIG_CMAKE ""
    CACHE
    STRING
    "Path to the pxrConfig.cmake file, located in the USD install folder by default."
)
# Let pxrConfig.cmake find its dependencies (TBB, MaterialX...) in the USD install folder
get_filename_component(PXR_ROOT "${PXR_CONFIG_CMAKE}" DIRECTORY)
list(APPEND CMAKE_PREFIX_PATH "${PXR_ROOT}")

include(${PXR_CONFIG_CMAKE})

add_subdirectory(src)