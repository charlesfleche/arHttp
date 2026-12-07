set(_lib ${CMAKE_PROJECT_NAME})

add_library(${_lib}
  MODULE
  httplib.h
  resolver.cpp
  resolver.h
  plugInfo.json
)
target_link_libraries(${_lib}
  ar
  tf
)
target_compile_features(${_lib}
  PRIVATE
  cxx_std_17
)
target_include_directories(${_lib}
  PRIVATE
  ${CMAKE_CURRENT_SOURCE_DIR}
)
set_target_properties(${_lib}
  PROPERTIES
    PREFIX ""
)

# Making plugInfo.json available to tests

set(PLUG_INFO_LIBRARY_NAME ${_lib}${CMAKE_SHARED_MODULE_SUFFIX})
configure_file(plugInfo.json ${CMAKE_CURRENT_BINARY_DIR}/${_lib}/resources/plugInfo.json
  @ONLY
)

install(
  TARGETS ${_lib}
  LIBRARY DESTINATION .
)

install(
  FILES ${CMAKE_CURRENT_BINARY_DIR}/${_lib}/resources/plugInfo.json
  DESTINATION ${_lib}/resources
)
