#
# Copyright 2018 Comcast Cable Communications Management, LLC
# 
# Licensed under the Apache License, Version 2.0 (the "License");
# you may not use this file except in compliance with the License.
# You may obtain a copy of the License at
# 
#     http://www.apache.org/licenses/LICENSE-2.0
# 
# Unless required by applicable law or agreed to in writing, software
# distributed under the License is distributed on an "AS IS" BASIS,
# WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
# See the License for the specific language governing permissions and
# limitations under the License.
# 
# SPDX-License-Identifier: Apache-2.0
#

# Modified by dwolaver. See the git history for changes.

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

add_compile_definitions(_REENTRANT _GNU_SOURCE _FILE_OFFSET_BITS=64)
add_compile_options(-Wall)
include_directories("${PROJECT_SOURCE_DIR}/include" common)

set(THREADS_PREFER_PTHREAD_FLAG ON)
find_package(Threads REQUIRED)

set(COMMON_SOURCES common/crtl_common.c common/crtl_file_io.c)

add_executable(curtail cli/crtl_main.c ${COMMON_SOURCES})
set_target_properties(curtail PROPERTIES RUNTIME_OUTPUT_DIRECTORY "${PROJECT_BINARY_DIR}/bin")

set(LIBRARY_SOURCES lib/crtl_lib.c ${COMMON_SOURCES})
add_library(curtail_shared SHARED ${LIBRARY_SOURCES})
add_library(curtail_static STATIC ${LIBRARY_SOURCES})
set_target_properties(curtail_shared curtail_static PROPERTIES OUTPUT_NAME curtail)
target_link_libraries(curtail_shared PRIVATE Threads::Threads)
target_link_libraries(curtail_static PRIVATE Threads::Threads)

# The library's version is separate from the project's. SOVERSION changes only
# when applications have to be rebuilt.
set_target_properties(curtail_shared PROPERTIES VERSION 0.0.0 SOVERSION 0)

install(TARGETS curtail curtail_shared curtail_static)
install(FILES "${PROJECT_SOURCE_DIR}/include/curtail.h" DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}")
