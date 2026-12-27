cmake_minimum_required(VERSION 3.15)
project(FoxRacing)

include("${CMAKE_CURRENT_SOURCE_DIR}/../FenixEngine/cmake/FenixGame.cmake")

set(FE_INCLUDE_OPENVR OFF CACHE BOOL "Include OpenVR" FORCE)

fenix_find_engine()
fenix_collect_imgui_sources(IMGUI_SOURCE_FILES VULKAN)

fenix_add_game_target(FoxRacing
  WIN32_EXE
  SOURCES main.cpp
  IMGUI_SOURCES ${IMGUI_SOURCE_FILES}
)

fenix_configure_game_target(FoxRacing
  PCH
  PIPEWIRE_X11
)

fenix_copy_resources(FoxRacing TARGET_NAME CopyResources_FoxRacing DESTINATION "${CMAKE_CURRENT_BINARY_DIR}/resources")
# fenix_compile_shaders(FoxRacing
#   SOURCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/resources/shaders"
#   OUTPUT_DIR "${CMAKE_CURRENT_BINARY_DIR}/resources/shaders"
#   TARGET_NAME SPIRV_Shaders_FoxRacing
#   DEFINES -DFE_VULKAN
# )
if(TARGET SPIRV_Shaders_FoxRacing AND TARGET CopyResources_FoxRacing)
  add_dependencies(SPIRV_Shaders_FoxRacing CopyResources_FoxRacing)
endif()
