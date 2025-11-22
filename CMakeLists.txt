cmake_minimum_required(VERSION 3.10.0)
project(MicroUIMyTry VERSION 0.1.0 LANGUAGES C CXX)

add_subdirectory(DEPENDENCIES/SDL)

add_executable(MicroUIMyTry 
    main.cpp
    microui.h microui.c
    renderer.h renderer.c
    atlas.inl
    stb_image_write.h
)

target_link_libraries(MicroUIMyTry PRIVATE SDL3::SDL3 opengl32)

