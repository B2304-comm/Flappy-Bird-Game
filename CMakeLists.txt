cmake_minimum_required(VERSION 3.20)
project(FlappyBirdGame LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

include(FetchContent)

set(SFML_BUILD_AUDIO TRUE CACHE BOOL "" FORCE)
set(SFML_BUILD_EXAMPLES FALSE CACHE BOOL "" FORCE)
set(SFML_BUILD_DOC FALSE CACHE BOOL "" FORCE)

FetchContent_Declare(
    SFML
    GIT_REPOSITORY https://github.com/SFML/SFML.git
    GIT_TAG 2.6.2
)
FetchContent_MakeAvailable(SFML)

add_executable(FlappyBird src/main.cpp)
target_link_libraries(FlappyBird PRIVATE sfml-graphics sfml-window sfml-system sfml-audio)

add_custom_command(TARGET FlappyBird POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_CURRENT_SOURCE_DIR}/Assets
            $<TARGET_FILE_DIR:FlappyBird>/Assets
)

if (WIN32)
    add_custom_command(TARGET FlappyBird POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E copy_if_different
                $<TARGET_RUNTIME_DLLS:FlappyBird>
                $<TARGET_FILE_DIR:FlappyBird>
        COMMAND_EXPAND_LISTS
    )
endif()
