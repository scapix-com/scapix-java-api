cmake_minimum_required(VERSION 3.28...4.5)

project(scapix-java-api VERSION 2.5.0 LANGUAGES CXX)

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

# Generate C++ headers from compiled Java classes at build time.
#
# scapix_java_headers(
#     TARGET <target>
#     CLASSES <path>...
#     [CLASS_PATH <path>...]
#     [INCLUDE <name>...]
#     [EXCLUDE <name>...]
#     [DEPENDS <target or file>...]
# )
#
# <target>    Interface library to create: headers <scapix/java_api/...>, linked with scapix::java_api.
# CLASSES     Files *.jar, *.class or directories to generate headers for, relative to current source directory.
# CLASS_PATH  Other libraries used by these classes. Java platform (SCAPIX_JNI_PLATFORM_CLASSES) is always added.
# INCLUDE     Generate only these packages (with subpackages) or classes: com.example, com.example.Api.
# EXCLUDE     Do not generate these packages or classes. Members which use classes not selected by INCLUDE
#             and EXCLUDE are skipped, unless these classes are also in CLASS_PATH (generated separately).
# DEPENDS     Targets which build CLASSES or CLASS_PATH, like add_jar() target.

function(scapix_java_headers)
  cmake_parse_arguments(PARSE_ARGV 0 arg "" "TARGET" "CLASSES;CLASS_PATH;INCLUDE;EXCLUDE;DEPENDS")

  if(arg_UNPARSED_ARGUMENTS)
    message(FATAL_ERROR "scapix_java_headers: unknown arguments: ${arg_UNPARSED_ARGUMENTS}")
  endif()
  if(NOT arg_TARGET OR NOT arg_CLASSES)
    message(FATAL_ERROR "scapix_java_headers: TARGET and CLASSES are required")
  endif()

  # Host tool: downloaded only if this function is used.

  if(NOT TARGET scapix::scapix_java)
    find_package(ScapixJava 2.5.0 REQUIRED)
  endif()

  set(depends ${arg_DEPENDS})

  foreach(list IN ITEMS CLASSES CLASS_PATH)
    set(paths "")
    foreach(path IN LISTS arg_${list})
      cmake_path(ABSOLUTE_PATH path NORMALIZE)
      list(APPEND paths "${path}")
      if(IS_DIRECTORY "${path}")
        file(GLOB_RECURSE files CONFIGURE_DEPENDS "${path}/*.class" "${path}/*.jar")
        list(APPEND depends ${files})
      else()
        list(APPEND depends "${path}")
      endif()
    endforeach()
    set(${list} "${paths}")
  endforeach()

  list(APPEND CLASS_PATH "${SCAPIX_JNI_PLATFORM_CLASSES}")
  if(CMAKE_HOST_WIN32)
    list(JOIN CLASS_PATH "$<SEMICOLON>" CLASS_PATH)
  else()
    list(JOIN CLASS_PATH ":" CLASS_PATH)
  endif()

  set(filters "")
  foreach(name IN LISTS arg_INCLUDE)
    list(APPEND filters --include "${name}")
  endforeach()
  foreach(name IN LISTS arg_EXCLUDE)
    list(APPEND filters --exclude "${name}")
  endforeach()

  set(output_dir "${CMAKE_CURRENT_BINARY_DIR}/scapix_java_headers/${arg_TARGET}")
  file(MAKE_DIRECTORY "${output_dir}/scapix/java_api")

  # scapix_java writes only changed headers.

  add_custom_command(
    OUTPUT "${output_dir}/headers.stamp"
    COMMAND scapix::scapix_java --class-path "${CLASS_PATH}" --output "${output_dir}/scapix/java_api" ${filters} ${CLASSES}
    COMMAND "${CMAKE_COMMAND}" -E touch "${output_dir}/headers.stamp"
    DEPENDS ${depends} scapix::scapix_java
    COMMENT "Generating C++ headers: ${arg_TARGET}"
    VERBATIM
  )
  add_custom_target(${arg_TARGET}_generate DEPENDS "${output_dir}/headers.stamp")

  add_library(${arg_TARGET} INTERFACE)
  add_dependencies(${arg_TARGET} ${arg_TARGET}_generate)
  target_include_directories(${arg_TARGET} INTERFACE "${output_dir}")
  target_link_libraries(${arg_TARGET} INTERFACE scapix::java_api)
endfunction()
