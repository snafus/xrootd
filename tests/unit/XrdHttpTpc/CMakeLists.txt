# The shared state of a pull in blocks names libcurl's result codes.
find_package(CURL REQUIRED)

add_library(XrdHttpTpcUtils
  ${PROJECT_SOURCE_DIR}/src/XrdHttpTpc/XrdHttpTpcUtils.cc
  ${PROJECT_SOURCE_DIR}/src/XrdHttpTpc/XrdHttpTpcPullOptions.cc
  ${PROJECT_SOURCE_DIR}/src/XrdHttpTpc/XrdHttpTpcBlockPull.cc
  ${PROJECT_SOURCE_DIR}/src/XrdHttpTpc/XrdHttpTpcRetry.cc
)

target_link_libraries(XrdHttpTpcUtils
        PUBLIC
        OpenSSL::SSL
        OpenSSL::Crypto
        CURL::libcurl
        ${CMAKE_THREAD_LIBS_INIT})

add_unit_tests(
  SOURCES
    XrdHttpTpcUtils.cc
    XrdHttpTpcPullOptions.cc
    XrdHttpTpcBlockPull.cc
    XrdHttpTpcRetry.cc
  LIBRARIES XrdHttpTpcUtils)

# The tested code links XrdServer, which a client-only build does not have
if(TARGET XrdServer)
  add_unit_tests(stream
    SOURCES
      XrdHttpTpcStream.cc
      ${PROJECT_SOURCE_DIR}/src/XrdHttpTpc/XrdHttpTpcStream.cc
    LIBRARIES
      XrdServer
      XrdUtils
  )
endif()
