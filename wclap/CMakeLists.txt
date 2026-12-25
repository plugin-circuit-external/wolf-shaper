# Wolf Shaper as a WCLAP, see docs/dpf.md in circuit-forge
cmake_minimum_required(VERSION 3.25)
project(wolf-shaper VERSION 1.0.2 LANGUAGES C CXX ASM)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CIRCUIT_FORGE "${CMAKE_CURRENT_LIST_DIR}/../../circuit-forge" CACHE PATH "circuit-forge checkout")

set(SRC "${CMAKE_CURRENT_LIST_DIR}/../src")
set(FILTERS "${CMAKE_CURRENT_LIST_DIR}/../libs/DSPFilters")
set(CIRCUIT_FORGE_DPF "${CMAKE_CURRENT_LIST_DIR}/../dpf")
include("${CIRCUIT_FORGE}/cmake/circuit-forge-dpf.cmake")

set(BUNDLE "${CMAKE_BINARY_DIR}/wolf-shaper.wclap")
add_executable(wolf-shaper "${SRC}/Utils/src/Mathf.cpp" "${SRC}/Structures/src/Graph.cpp")
target_include_directories(wolf-shaper PRIVATE "${SRC}" "${SRC}/Structures" "${SRC}/Widgets" "${SRC}/Utils" "${SRC}/Resources" "${FILTERS}/include")

if(EMSCRIPTEN)
    file(GLOB WIDGETS CONFIGURE_DEPENDS "${SRC}/Widgets/src/*.cpp")
    target_sources(wolf-shaper PRIVATE ${WIDGETS} "${SRC}/Structures/src/Margin.cpp" "${SRC}/Structures/src/Animation.cpp"
        "${SRC}/Resources/Fonts/chivo_bold.cpp" "${SRC}/Resources/Fonts/chivo_italic.cpp" "${SRC}/WolfShaperUI.cpp")
    circuit_forge_dpf_editor(wolf-shaper BUNDLE "${BUNDLE}" INFO "${SRC}")
else()
    target_sources(wolf-shaper PRIVATE "${SRC}/WolfShaperPlugin.cpp" "${SRC}/Structures/src/Oversampler.cpp" "${SRC}/Structures/src/ParamSmooth.cpp")
    foreach(name Butterworth Biquad Cascade Filter Param PoleFilter RBJ Bessel RootFinder)
        target_sources(wolf-shaper PRIVATE "${FILTERS}/source/${name}.cpp")
    endforeach()
    target_compile_definitions(wolf-shaper PRIVATE WCLAP_DPF_VERSION="${PROJECT_VERSION}"
        WCLAP_DPF_DESCRIPTION="Waveshaping distortion plugin with spline-based graph.")
    circuit_forge_dpf_module(wolf-shaper BUNDLE "${BUNDLE}" INFO "${SRC}")
endif()
