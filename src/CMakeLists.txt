luwow_add_library(Noctua.OsLibrary
    NAME os
    MODES SERIAL
    SOURCES
        Library.h
        Library.cpp
)
target_include_directories(Noctua.OsLibrary PRIVATE ${OS_ROOT}/src)
if(WIN32)
    target_compile_definitions(Noctua.OsLibrary PRIVATE NOMINMAX)
    target_link_libraries(Noctua.OsLibrary PRIVATE advapi32 psapi)
endif()
