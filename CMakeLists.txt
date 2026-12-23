cmake_minimum_required(VERSION 3.28...4.5)

project(scapix-java-api VERSION 2.4.0 LANGUAGES CXX)

find_package(ScapixJNI 2.9.0 REQUIRED)

set(SCAPIX_JAVA_API "" CACHE STRING "Java platform (android-37, jdk-25, etc.) or path to generated headers (empty: select automatically)")

set(platforms_dir "${CMAKE_CURRENT_SOURCE_DIR}/platforms")

# Selected platform is not cached: it follows changes of JDK or Android API level.

if(SCAPIX_JAVA_API)
  set(platform "${SCAPIX_JAVA_API}")
else()
  if(ANDROID)
    set(prefix "android")
    if(ANDROID_PLATFORM_LEVEL) # NDK toolchain file: CMAKE_SYSTEM_VERSION is 1
      set(version "${ANDROID_PLATFORM_LEVEL}")
    else() # CMake built-in Android support
      set(version "${CMAKE_SYSTEM_VERSION}")
    endif()
  else()
    # JDK found by FindJNI (in scapix-jni): its JVM is linked. FindJava may find another JDK.

    set(prefix "jdk")
    get_target_property(version scapix::jni SCAPIX_JNI_JDK_VERSION)
    if(NOT version)
      message(WARNING "SCAPIX_JAVA_API: unknown JDK version (JAVA_INCLUDE_PATH: ${JAVA_INCLUDE_PATH}), using latest platform. Set SCAPIX_JAVA_API to select another.")
    endif()
  endif()

  # Latest platform, if there are no headers for requested version.

  set(platform "${prefix}-${version}")
  if(NOT IS_DIRECTORY "${platforms_dir}/${platform}")
    file(GLOB platforms RELATIVE "${platforms_dir}" "${platforms_dir}/${prefix}-*")
    list(FILTER platforms INCLUDE REGEX "^${prefix}-[0-9]+$")
    list(SORT platforms COMPARE NATURAL)
    list(GET platforms -1 platform)
  endif()
endif()

cmake_path(SET platform_dir NORMALIZE "${platform}")
cmake_path(ABSOLUTE_PATH platform_dir BASE_DIRECTORY "${platforms_dir}")
string(REGEX REPLACE "/$" "" platform_dir "${platform_dir}") # FILENAME is empty with trailing slash

if(NOT IS_DIRECTORY "${platform_dir}/scapix/java_api")
  message(FATAL_ERROR "SCAPIX_JAVA_API: headers not found: ${platform_dir}/scapix/java_api")
endif()

message(STATUS "SCAPIX_JAVA_API: ${platform}")

add_library(scapix_java_api INTERFACE)
add_library(scapix::java_api ALIAS scapix_java_api)

target_include_directories(scapix_java_api INTERFACE "${platform_dir}")
target_link_libraries(scapix_java_api INTERFACE scapix::jni)

# Headers are shown in IDE.

file(GLOB_RECURSE headers CONFIGURE_DEPENDS "${platform_dir}/scapix/java_api/*.h")
cmake_path(GET platform_dir FILENAME platform_name)
source_group(TREE "${platform_dir}/scapix/java_api" PREFIX "${platform_name}" FILES ${headers})
target_sources(scapix_java_api PRIVATE ${headers})
