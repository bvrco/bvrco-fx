cmake_minimum_required(VERSION 3.22)

# ---- platform settings that must come BEFORE project() --------------------------------------------
if(APPLE)
    # Universal binary: Intel + Apple Silicon
    set(CMAKE_OSX_ARCHITECTURES "arm64;x86_64" CACHE STRING "" FORCE)
    set(CMAKE_OSX_DEPLOYMENT_TARGET "10.15" CACHE STRING "Minimum macOS version" FORCE)
endif()
if(MSVC)
    # Static CRT: no Visual C++ redistributable needed on the user's machine
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
endif()

project(bvrco_fx VERSION 0.1.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

option(BVRCO_BUILD_PLUGIN "Build the VST3/AU plugin" ON)
option(BVRCO_BUILD_TESTS  "Build the headless DSP test-suite" ON)
option(BVRCO_COPY_AFTER_BUILD "Copy the plugin to the system plugin folder after building (local dev)" OFF)
set(BVRCO_JUCE_PATH "" CACHE PATH "Use a local JUCE checkout instead of downloading one")

# ---- JUCE -------------------------------------------------------------------------------------------
if(BVRCO_JUCE_PATH)
    add_subdirectory(${BVRCO_JUCE_PATH} JUCE EXCLUDE_FROM_ALL)
else()
    include(FetchContent)
    FetchContent_Declare(JUCE
        GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
        GIT_TAG        8.0.6
        GIT_SHALLOW    ON)
    FetchContent_MakeAvailable(JUCE)
endif()

# ---- DSP engine sources: GUI-free, shared by the plugin and the headless test-suite --------------------
# (Compiled directly into each target: JUCE module sources must not be built into a separate static
#  library as well, or the plugin would link duplicate JUCE symbols.)
set(BVRCO_DSP_SOURCES
    ${CMAKE_CURRENT_SOURCE_DIR}/Source/Engine/Engine.cpp
    ${CMAKE_CURRENT_SOURCE_DIR}/Source/Presets/FactoryPresets.cpp)
set(BVRCO_SOURCE_DIR ${CMAKE_CURRENT_SOURCE_DIR}/Source)

if(BVRCO_BUILD_TESTS)
    enable_testing()
    add_executable(bvrco_dsp_tests Tests/DspTests.cpp ${BVRCO_DSP_SOURCES})
    target_include_directories(bvrco_dsp_tests PRIVATE ${BVRCO_SOURCE_DIR})
    target_compile_definitions(bvrco_dsp_tests PRIVATE JUCE_USE_CURL=0 JUCE_WEB_BROWSER=0)
    target_link_libraries(bvrco_dsp_tests PRIVATE
        juce::juce_core juce::juce_audio_basics juce::juce_recommended_config_flags)
    add_test(NAME dsp COMMAND bvrco_dsp_tests)
endif()

if(BVRCO_BUILD_PLUGIN)
    add_subdirectory(Source/Plugin)
endif()
