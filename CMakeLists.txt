#
# USAGE: CXX=clang++-23 cmake -S . -B build --fresh -D CMAKE_CXX_STANDARD=23
#            CXX=g++-16 cmake -S . -B build --fresh -D CMAKE_CXX_STANDARD=23
#
cmake_minimum_required(VERSION 4.5)

project(
    asio
    DESCRIPTION "Modularized asio for C++20"
    HOMEPAGE_URL "https://github.com/DanielaE/asio/tree/module"
    LANGUAGES CXX
    VERSION 1.40.0.24
)

include(cmake/enable_import_std.cmake)

file(GLOB_RECURSE _public_headers "include/asio/*.hpp" "include/asio/*.ipp")
if(CMAKE_CXX_STANDARD LESS 20)
    list(FILTER _public_headers EXCLUDE REGEX [=[.*/experimental/.*]=])
endif()

set(ASIO_PUBLIC_DEFINITIONS ASIO_DISABLE_BOOST_CONTEXT_FIBER ASIO_NO_DEPRECATED ASIO_STANDALONE)

find_package(Threads REQUIRED)
set(_dependencies DEPENDENCIES Threads)

option(ASIO_ENABLE_SSL "Enable SSL support for ASIO module" ON)
if(ASIO_ENABLE_SSL)
    find_package(OpenSSL REQUIRED)
    list(APPEND ASIO_PUBLIC_DEFINITIONS ASIO_USE_SSL)
    # Add OpenSSL include directories for module compilation
    message(STATUS "ASIO: SSL support enabled with OpenSSL at ${OPENSSL_INCLUDE_DIR}")
    list(APPEND _dependencies OpenSSL)
    set(_SSL_IMPL include/asio/ssl/impl/src.hpp)
else()
    message(AUTHOR_WARNING "ASIO: SSL support is disabled! (use -D ASIO_ENABLE_SSL=ON to enable)")
    set(_SSL_IMPL)
endif()

# ---- Declare module (standalone) library ----

if(CMAKE_CXX_STANDARD GREATER_EQUAL 20) # XXX
    add_library(asio STATIC)
    add_library(asio::asio ALIAS asio)

    option(ASIO_IMPORT_STD "Enable 'import std;' support for ASIO module" ${PROJECT_IS_TOP_LEVEL})
    if(ASIO_IMPORT_STD AND CMAKE_CXX_STDLIB_MODULES_JSON)
        target_compile_definitions(asio PRIVATE ASIO_HAS_IMPORT_STD)
        target_compile_features(asio PUBLIC cxx_std_23)
    elseif(ASIO_IMPORT_STD)
        target_compile_features(asio PUBLIC cxx_std_20)
        message(
            FATAL_ERROR
            "ASIO: import std; is not supported by toolchein (use -D ASIO_IMPORT_STD=OFF)"
        )
    else()
        target_compile_features(asio PUBLIC cxx_std_17)
    endif()

    option(ASIO_ATTACH_TO_GLOBAL_MODULE "Enable 'extern \"C++\" block for ASIO module" OFF)
    if(ASIO_IMPORT_STD AND ASIO_ATTACH_TO_GLOBAL_MODULE)
        target_compile_definitions(asio PRIVATE ASIO_ATTACH_TO_GLOBAL_MODULE)
    elseif(ASIO_IMPORT_STD)
        message(
            AUTHOR_WARNING
            "ASIO: supports import fmt; only!"
            " (use -D ASIO_ATTACH_TO_GLOBAL_MODULE=ON to enable #include <asio>)"
        )
    endif()

    if(CMAKE_CXX_STANDARD LESS 20)
        set_target_properties(asio PROPERTIES CXX_SCAN_FOR_MODULES OFF)
        target_sources(
            asio
            PRIVATE include/asio/impl/src.hpp ${_SSL_IMPL}
            PUBLIC FILE_SET HEADERS BASE_DIRS include module FILES ${_public_headers} include/asio.hpp
        )

    else()
        set_target_properties(asio PROPERTIES CXX_SCAN_FOR_MODULES ON)
        target_sources(
            asio
            PUBLIC
                FILE_SET modules TYPE CXX_MODULES BASE_DIRS module FILES module/asio.ixx
                FILE_SET HEADERS
                    BASE_DIRS include module
                    FILES ${_public_headers} include/asio.hpp module/asio-gmf.h module/asio-std_all.h
        )
    endif()

    target_compile_definitions(
        asio
        PUBLIC #
            ${ASIO_PUBLIC_DEFINITIONS}
        PRIVATE #
            ASIO_SEPARATE_COMPILATION
        # see include/asio/detail/config.hpp
        # and module/asio-gmf.h
    )

    if(MSVC)
        if(CMAKE_CXX_STANDARD GREATER 20)
            # right, but please don't complain about #includes in the module purview
            target_compile_options(asio PRIVATE /wd5244)
            # NOTE: from DanielaE: I do mean C++23!
            target_compile_options(
                asio
                PRIVATE
                    /utf-8
                    /Zc:__cplusplus
                    /Zc:throwingNew
                    /Zc:inline
                    /Zc:externConstexpr
                    /Zc:templateScope
                    /Zc:checkGwOdr
                    /Zc:enumTypes
            )
        endif()
    elseif(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
        target_compile_options(
            asio
            PRIVATE -Wno-include-angled-in-module-purview -Wall -Wextra -Wpedantic -Werror
        )
    elseif(CMAKE_CXX_COMPILER_ID MATCHES "GNU")
        target_compile_options(
            asio
            PRIVATE -Wall -Wextra -Wpedantic -Wextra-semi -Wshadow
        )
    endif()

    target_link_libraries(asio PUBLIC Threads::Threads)
    if(MINGW)
        target_link_libraries(asio PUBLIC bcrypt mswsock ws2_32)
    endif()
endif() # XXX

# ---- Declare interface (header only) library ----

add_library(asio_header INTERFACE)
add_library(asio::asio_header ALIAS asio_header)
target_sources(asio_header INTERFACE FILE_SET HEADERS BASE_DIRS include FILES ${_public_headers})
if(ASIO_ENABLE_SSL)
    if(TARGET asio)
        target_link_libraries(asio PUBLIC OpenSSL::SSL OpenSSL::Crypto)
    endif()
    target_link_libraries(asio_header INTERFACE OpenSSL::SSL OpenSSL::Crypto)
endif()

target_compile_definitions(asio_header INTERFACE ${ASIO_PUBLIC_DEFINITIONS})
target_compile_features(asio_header INTERFACE cxx_std_17)
if(MINGW)
    target_link_libraries(asio_header INTERFACE bcrypt mswsock ws2_32)
endif()
target_link_libraries(asio_header INTERFACE Threads::Threads)

#
# Install the libraries and its FILE_SET's.
#
include(cmake/asio-install-library.cmake)

asio_install_library(asio TARGETS asio asio_header ${_dependencies})

enable_testing()

option(ASIO_BUILD_EXAMPLES "Build ASIO module usage example" ${PROJECT_IS_TOP_LEVEL})
if(ASIO_BUILD_EXAMPLES)
    add_subdirectory(src/examples)
endif()
