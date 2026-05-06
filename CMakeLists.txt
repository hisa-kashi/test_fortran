cmake_minimum_required(VERSION 3.15)

set(CMAKE_Fortran_COMPILER "gfortran")

enable_language(Fortran)

project(MyFortranProject LANGUAGES Fortran)

set(CMAKE_Fortran_FLAGS "-g")

file(GLOB APP_SOURCES CONFIGURE_DEPENDS
	"${CMAKE_CURRENT_SOURCE_DIR}/src/*.f90"
)

add_executable(app ${APP_SOURCES})

set_target_properties(app PROPERTIES
	RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/bin"
)