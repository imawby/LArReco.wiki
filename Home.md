Welcome to the LArReco wiki!

When create a LArReco PR, need to update the CMakeLists.txt to match the larpandoracontent version

In project version section
set(${PROJECT_NAME}_VERSION_MAJOR 03)
set(${PROJECT_NAME}_VERSION_MINOR 23)
set(${PROJECT_NAME}_VERSION_PATCH 00)

And in dependencies version section

set(LAR_CONTENT_LIBRARY_NAME "LArContent")
find_package(${LAR_CONTENT_LIBRARY_NAME} 03.23.00 REQUIRED)

if(PANDORA_LIBTORCH)
    set(LAR_DL_CONTENT_LIBRARY_NAME "LArDLContent")
    find_package(${LAR_DL_CONTENT_LIBRARY_NAME} 03.23.00 REQUIRED)

