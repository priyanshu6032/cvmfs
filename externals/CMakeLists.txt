
# provides setup_external_build_mode()
include(${CMAKE_SOURCE_DIR}/cmake/Modules/ExternalDepMacros.cmake)

set(EXTERNALS_INSTALL_TARGETS "")

add_subdirectory(libarchive)
add_subdirectory(json)

add_custom_target(install_externals
  COMMAND ${CMAKE_COMMAND} --install ${CMAKE_BINARY_DIR}
     --component external_deps
     --prefix ${EXTERNALS_INSTALL_LOCATION}
  COMMENT "Installing external dependencies to ${EXTERNALS_INSTALL_LOCATION}"
  DEPENDS ${EXTERNALS_INSTALL_TARGETS}
)
include(FetchContent)

if(BUILTIN_EXTERNALS)
    message(STATUS "Configuring external dependency: zlib 1.2.8")

    # 1. Replicate the CVMFS build flags from the old Makefile
    set(BUILD_SHARED_LIBS OFF CACHE BOOL "Build only static zlib" FORCE)
    set(SKIP_INSTALL_ALL OFF CACHE BOOL "Allow installing zlib" FORCE)

    # 2. Download and extract (Replaces do_extract)
    FetchContent_Declare(
        zlib_ext
        URL      https://zlib.net/fossils/zlib-1.2.8.tar.gz
        # It is highly recommended to add a URL_HASH here in production
    )

    # 3. Build (Replaces do_build)
    FetchContent_MakeAvailable(zlib_ext)

    # 4. Replicate the custom compiler flags (Replaces makeHook.sh)
    # CMake creates a target named 'zlibstatic' when BUILD_SHARED_LIBS is OFF
    if(TARGET zlibstatic)
        set_property(TARGET zlibstatic PROPERTY POSITION_INDEPENDENT_CODE ON)
        target_compile_definitions(zlibstatic PRIVATE 
            _LARGEFILE64_SOURCE=1 
            HAVE_HIDDEN 
            NO_vsnprintf
        )
        
        # Install zlib files
        install(TARGETS zlibstatic
                LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR} COMPONENT external_deps
                ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR} COMPONENT external_deps)
        install(FILES ${zlib_ext_BINARY_DIR}/zconf.h ${zlib_ext_SOURCE_DIR}/zlib.h
                DESTINATION include COMPONENT external_deps)
        
        # Create and install CMake config files for zlib
        file(WRITE ${zlib_ext_BINARY_DIR}/ZLIBConfig.cmake "
include(CMakeFindDependencyMacro)
add_library(ZLIB::ZLIB ALIAS zlibstatic)
get_target_property(ZLIB_INCLUDE_DIRS zlibstatic INTERFACE_INCLUDE_DIRECTORIES)
")
        install(FILES ${zlib_ext_BINARY_DIR}/ZLIBConfig.cmake
                DESTINATION ${CMAKE_INSTALL_LIBDIR}/cmake/ZLIB COMPONENT external_deps)
        
        # Alias the target so it's easier to reference in the main CVMFS CMakeLists
        add_library(ZLIB::ZLIB ALIAS zlibstatic)
        list(APPEND EXTERNALS_INSTALL_TARGETS zlibstatic)
    endif()
endif()