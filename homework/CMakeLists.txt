cmake_minimum_required(VERSION 3.10)
project(HomeworkSolverAndFormatter VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(formatter_lib)
add_subdirectory(solver_application)

include(InstallRequiredSystemLibraries)
set(CPACK_PACKAGE_CONTACT "anth3na3@example.com")
set(CPACK_PACKAGE_VENDOR "TP-Labs")
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Solver application with formatter library")

if(WIN32)
    set(CPACK_GENERATOR "WIX;ZIP")
elseif(APPLE)
    set(CPACK_GENERATOR "DragNDrop;TGZ")
else()
    set(CPACK_GENERATOR "DEB;RPM;TGZ")
    set(CPACK_DEBIAN_PACKAGE_SHLIBDEPS ON)
    set(CPACK_RPM_PACKAGE_RELEASE 1)
endif()

include(CPack)
