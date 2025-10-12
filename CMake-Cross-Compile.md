| :warning: Broken Links Ahead! |
|:----------------------------------------------|
|This Wiki page is under construction. Feel free to contribute ([[Guidelines]]), fix broken links, restore images, update no longer valid statements, etc and help bring the CHIP wiki back to life. Let's revive the [archived CHIP wiki](https://web.archive.org/web/20201112031913/http://www.chip-community.org/index.php/Main_Page) and make it editable again. When all broken links and all other issues with this page are fixed, this header should be removed.|


(source: https://web.archive.org/web/20200223184254/http://www.chip-community.org:80/index.php/CMake\_Cross\_Compile)



















# CMake Cross Compile

























## Contents



  - [1
    Goals](#Goals)
  - [2 Prepare your
    environment](#Prepare_your_environment)
      - [2.1
        Pre-Requisites](#Pre-Requisites)
      - [2.2 Setup
        BUILDROOT](#Setup_BUILDROOT)
      - [2.3 Setup
        CMake](#Setup_CMake)
  - [3 Cross
    compile your project](#Cross_compile_your_project)



# Goals

  - Cross Compile your C/C++ project for C.H.I.P. platform.
  - Using
    [CMake](https://web.archive.org/web/20200223184254/https://cmake.org/)
    tool.
  - Without rely on the [C.H.I.P. SDK virtual
    machine](https://web.archive.org/web/20200223184254/http://docs.getchip.com/chip.html#installing-c-h-i-p-sdk).

# Prepare your environment

## Pre-Requisites

  - A linux distribution.
  - GCC/G++ - Version \< 6.x (else BUILDROOT will not compile).

## Setup BUILDROOT

  - [Install
    BUILDROOT](https://web.archive.org/web/20200223184254/http://docs.getchip.com/chip.html#flash-chip-firmware)
    as described here:



``` 
  git clone https://github.com/NextThingCo/CHIP-buildroot
  cd ~/CHIP-buildroot
  make chip_defconfig
```

  - Customize BUILDROOT (be sure to include the TOOLCHAIN):



``` 
  make nconfig
```

  - Build BUILDROOT by:



``` 
  make
```

## Setup CMake

  - Create a file named **chip\_toolchain.cmake** with the following
    content:



``` 
  # C.H.I.P. / ARM

  set(BUILDROOT_DIR ${_BUILDROOT_DIR}/CHIP-buildroot)

  set(BUILD_DIR     ${BUILDROOT_DIR}/output)
  set(STAGING_DIR   ${BUILD_DIR}/staging)
  set(HOST_DIR      ${BUILD_DIR}/host) 
  set(TARGET_DIR    ${BUILD_DIR}/target)

  # Symbol define for conditional C/C++ pre-processing

  add_definitions(-D_PLATFORM_CHIP)

  # CMake toolchain

  set(CMAKE_SYSTEM_NAME CHIP)
  set(CMAKE_SYSTEM_VERSION 1)

  set(TOOLCHAIN_DIR      ${HOST_DIR}/opt/ext-toolchain/bin)

  set(CMAKE_C_COMPILER   ${TOOLCHAIN_DIR}/arm-linux-gnueabihf-gcc)
  set(CMAKE_CXX_COMPILER ${TOOLCHAIN_DIR}/arm-linux-gnueabihf-g++)

  set(
    CMAKE_FIND_ROOT_PATH 
    ${TARGET_DIR}
    ${TARGET_DIR}/usr/lib
  )

  include_directories(
    ${HOST_DIR}/usr/include
    ${TARGET_DIR}/usr/include
    ${HOST_DIR}/usr/arm-buildroot-linux-gnueabihf/sysroot/usr/include
  )

  set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
  set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
  set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
```

  - In your project **CMakeLists.txt** file set the variable
    **\_BUILDROOT\_DIR** to the path of your **CHIP-buildroot** folder.

# Cross compile your project

Before run CMake, add to its command line the parameter:

``` 
   -DCMAKE_TOOLCHAIN_FILE=chip_toolchain.cmake
```

That's all, I hope\! :)





