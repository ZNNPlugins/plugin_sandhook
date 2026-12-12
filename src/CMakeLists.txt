set(CMAKE_POSITION_INDEPENDENT_CODE ON)
if (ANDROID_ABI STREQUAL "armeabi")
    set(ZNN_LEGACY ON)
    set(CMAKE_CXX_STANDARD 14)
    add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-Wno-c++1z-extensions>)
else ()
    set(ZNN_LEGACY OFF)
    set(CMAKE_CXX_STANDARD 20)
endif ()
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_compile_options($<$<COMPILE_LANGUAGE:CXX>:-fno-rtti>)
if (NOT ZNN_LEGACY)
    find_package(cxx REQUIRED CONFIG)
endif ()
add_subdirectory(external)
set(ZNN_PLUGIN_SUPPORT_SOURCES
    process/self.cpp
    process/maps.cpp
    process/bti.cpp
    process/code_patch.cpp
    process/code_protect.cpp
    process/code_write.cpp
    process/mem_query.cpp
    process/got_patch.cpp
)
if (ZNN_LEGACY)
    list(APPEND ZNN_PLUGIN_SUPPORT_SOURCES utils/legacy_compat.cpp)
endif ()
add_library(zn_plugin_support STATIC ${ZNN_PLUGIN_SUPPORT_SOURCES})
target_compile_options(zn_plugin_support PRIVATE -fexceptions -funwind-tables)
target_include_directories(zn_plugin_support PUBLIC ${CMAKE_CURRENT_SOURCE_DIR})
if (TARGET cxx::cxx)
    target_link_libraries(zn_plugin_support PUBLIC cxx::cxx)
endif ()

set(ZNN_COMMON_RUNTIME_LIBS log dl zn_plugin_support)
if (NOT ZNN_LEGACY)
    list(APPEND ZNN_COMMON_RUNTIME_LIBS c++abi unwind)
endif ()

add_library(zn_inline_sandhook SHARED
    hook/backend/sandhook.cpp
    hook/plugin_bind.cpp
    "${ZNN_METADATA_DIR}/inline.cpp"
)
set_target_properties(zn_inline_sandhook PROPERTIES
    OUTPUT_NAME "inline_sandhook"
    LIBRARY_OUTPUT_DIRECTORY "${CMAKE_SOURCE_DIR}/dist/${ANDROID_ABI}"
)
set(version_script "${CMAKE_CURRENT_SOURCE_DIR}/hook/inline_plugin.map")
target_include_directories(zn_inline_sandhook PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}/external/sandhook/nativehook/src/main/cpp
)
target_link_libraries(zn_inline_sandhook PRIVATE sandhook ${ZNN_COMMON_RUNTIME_LIBS})
target_link_options(zn_inline_sandhook PRIVATE
    -Wl,-z,max-page-size=16384
    -Wl,-z,common-page-size=16384
    -Wl,--undefined=znn_plugin_metadata
    -Wl,-z,nodelete
    -Wl,--exclude-libs,ALL
    "-Wl,--version-script=${version_script}"
)
set_property(TARGET zn_inline_sandhook APPEND PROPERTY LINK_DEPENDS "${version_script}")
target_compile_options(zn_inline_sandhook PRIVATE -Wall -Wextra -fvisibility=hidden -fvisibility-inlines-hidden)
if (NOT ZNN_LEGACY)
    target_link_options(zn_inline_sandhook PRIVATE -Wl,--eh-frame-hdr)
endif ()
target_compile_options(zn_inline_sandhook PRIVATE -fexceptions -funwind-tables)
if (CMAKE_STRIP)
    add_custom_command(TARGET zn_inline_sandhook POST_BUILD
        COMMAND "${CMAKE_STRIP}" --strip-unneeded "$<TARGET_FILE:zn_inline_sandhook>"
        VERBATIM)
endif ()

add_custom_target(plugins ALL DEPENDS zn_inline_sandhook)
