cmake_minimum_required(VERSION 3.8)
project(rerun_viewer_vendor)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)

include(ExternalProject)

set(RERUN_CLI_VERSION 0.24.1)
set(RERUN_CLI_URL https://github.com/rerun-io/rerun/releases/download/${RERUN_CLI_VERSION}/rerun-cli-${RERUN_CLI_VERSION}-x86_64-unknown-linux-gnu)
set(RERUN_CLI_BIN ${CMAKE_CURRENT_BINARY_DIR}/rerun-cli)

ExternalProject_Add(rerun_cli_download
  URL ${RERUN_CLI_URL}
  DOWNLOAD_NO_EXTRACT TRUE
  CONFIGURE_COMMAND ""
  BUILD_COMMAND ""
  INSTALL_COMMAND ${CMAKE_COMMAND} -E copy_if_different <DOWNLOADED_FILE> ${RERUN_CLI_BIN}
  LOG_DOWNLOAD ON
)

add_custom_target(rerun_cli ALL DEPENDS rerun_cli_download)

install(PROGRAMS ${RERUN_CLI_BIN}
  DESTINATION bin
)

ament_package()
