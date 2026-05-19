add_executable(solver solver.cpp)
target_link_libraries(solver formatter)
install(TARGETS solver DESTINATION bin)
