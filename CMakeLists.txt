cmake_minimum_required(VERSION 3.21)
cmake_policy(SET CMP0091 NEW)
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
project(NativeQuestHook LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# An .asi: Ultimate ASI Loader (https://www.nexusmods.com/witcher3/mods/13671, winmm.dll beside the game)
# loads every one it finds.
add_library(NativeQuestHook SHARED src/main.cpp src/engine.cpp src/listener.cpp src/log.cpp)
set_target_properties(NativeQuestHook PROPERTIES SUFFIX ".asi")
target_compile_options(NativeQuestHook PRIVATE /W4 /utf-8 /permissive-)
# The version the log starts with: tools/create-release.sh gives the release's
set(NQH_VERSION "dev build" CACHE STRING "The version shown in the log")
target_compile_definitions(NativeQuestHook PRIVATE NOMINMAX WIN32_LEAN_AND_MEAN NQH_VERSION="${NQH_VERSION}")

# Each build installs the .asi and the script mod into the game. The script mod's name sorts last because the game has to
# load it after the mods that extend its classes. It was modNativeQuestHook up to 1.1.0: the game can't load both.
set(W3_GAME_DIR "F:/Steam/steamapps/common/The Witcher 3" CACHE PATH "The game's folder")
set(NQH_MOD "${CMAKE_CURRENT_SOURCE_DIR}/mod/modzzz_NativeQuestHook")
add_custom_command(TARGET NativeQuestHook POST_BUILD
	COMMAND ${CMAKE_COMMAND} -E rm -rf "${W3_GAME_DIR}/mods/modNativeQuestHook"
	COMMAND ${CMAKE_COMMAND} -E rm -rf "${W3_GAME_DIR}/mods/modzzz_NativeQuestHook/content/scripts"
	COMMAND ${CMAKE_COMMAND} -E copy_directory "${NQH_MOD}" "${W3_GAME_DIR}/mods/modzzz_NativeQuestHook"
	COMMAND ${CMAKE_COMMAND} -E copy_if_different "$<TARGET_FILE:NativeQuestHook>" "${W3_GAME_DIR}/bin/x64_dx12/NativeQuestHook.asi"
	COMMENT "Installing NativeQuestHook.asi and modzzz_NativeQuestHook")
