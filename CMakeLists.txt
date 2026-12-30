# -----------------------------------------------------------------------------
# DO NOT EDIT! Automatically generated from template file:
# xcdl-package.jsonc
#
# This file is part of the µOS++ project (https://micro-os-plus.github.io/).
# Copyright (c) 2021-2026 Liviu Ionescu. All rights reserved.
#
# Permission to use, copy, modify, and/or distribute this software for any
# purpose is hereby granted, under the terms of the MIT license.
#
# If a copy of the license was not distributed with this file, it can be
# obtained from https://opensource.org/licenses/mit.
#
# -----------------------------------------------------------------------------

# This file is intended to be used by applications via:
#
# `add_subdirectory("xpacks/@micro-os-plus/micro-os-plus-iii-riscv")`
#
# This creates libraries that can be linked to a target with:
#
# ~~~
# target_link_libraries(your-target PUBLIC micro-os-plus::iii-riscv-common)
# target_link_libraries(your-target PUBLIC micro-os-plus::iii-riscv-qemu-virt-board)
# target_link_libraries(your-target PUBLIC micro-os-plus::iii-riscv-qemu-virt32-board)
# target_link_libraries(your-target PUBLIC micro-os-plus::iii-riscv)
# target_link_libraries(your-target PUBLIC micro-os-plus::iii-riscv-bare)
# target_link_libraries(your-target PUBLIC micro-os-plus::iii-riscv-qemu-virt)
# target_link_libraries(your-target PUBLIC micro-os-plus::iii-riscv-qemu-virt32)
# ~~~

# -----------------------------------------------------------------------------

# https://cmake.org/cmake/help/v3.20/
cmake_minimum_required (VERSION 3.20)
project (
  micro-os-plus-micro-os-plus-iii-riscv
  DESCRIPTION "A source code library with the µOS++ III RISC-V port (RV64/RV32, machine mode, one hart or SMP)"
  LANGUAGES C CXX ASM
)

# To access the optional functions, include the
# `cmake/micro-os-plus-build-helper.cmake` file from the
# `@micro-os-plus/build-helper` package.

if (COMMAND xpack_get_package_name_and_version)
  xpack_get_package_name_and_version (
    "${CMAKE_CURRENT_SOURCE_DIR}/package.json"
  )
  message (VERBOSE
           "Processing xpm package ${PACKAGE_JSON_NAME}@${PACKAGE_JSON_VERSION}..."
  )
endif ()

# -----------------------------------------------------------------------------

# Interface libraries are the main targets, which consumers (like embedded
# applications) link against. It defines the public API and properties of the
# library; sources are propagated to and compiled by each consumer.

# They are aliased using namespaced syntax (Project::Target). This is the
# canonical pattern for consumption via target_link_libraries(), whether the
# dependency is added via add_subdirectory(), FetchContent, or an installed
# package via find_package(). Using "::" lets CMake detect an invalid or
# misspelled target name at configure time, rather than silently passing it
# through to the linker as a plain string or flag. Note: alias targets are
# read-only; properties must be set on the underlying target, not on the alias
# itself.



# https://cmake.org/cmake/help/v3.20/command/add_library.html?highlight=interface#interface-libraries
# Visibility keywords: PRIVATE applies to the target itself; INTERFACE passes
# properties up to targets that link against it; PUBLIC does both.
add_library (micro-os-plus-iii-riscv-common-interface INTERFACE EXCLUDE_FROM_ALL)

target_include_directories (
  micro-os-plus-iii-riscv-common-interface 
  INTERFACE "include"
)

target_link_options (
  micro-os-plus-iii-riscv-common-interface 
  INTERFACE "LINKER:--no-warn-rwx-segments"
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (micro-os-plus-iii-riscv-common-interface)
endif ()

# -----------------------------------------------------------------------------
# Alias.

# https://cmake.org/cmake/help/v3.20/command/add_library.html#alias-libraries
add_library (
  micro-os-plus::iii-riscv-common ALIAS micro-os-plus-iii-riscv-common-interface
)
message (
  VERBOSE
  "> micro-os-plus::iii-riscv-common -> micro-os-plus-iii-riscv-common-interface"
)

# -----------------------------------------------------------------------------


# https://cmake.org/cmake/help/v3.20/command/add_library.html?highlight=interface#interface-libraries
# Visibility keywords: PRIVATE applies to the target itself; INTERFACE passes
# properties up to targets that link against it; PUBLIC does both.
add_library (micro-os-plus-iii-riscv-qemu-virt-board-interface INTERFACE EXCLUDE_FROM_ALL)

target_include_directories (
  micro-os-plus-iii-riscv-qemu-virt-board-interface 
  INTERFACE "qemu/virt/include"
)

target_sources (
  micro-os-plus-iii-riscv-qemu-virt-board-interface
  INTERFACE "qemu/virt/src/board.cpp"
            "qemu/virt/src/led.cpp"
            "qemu/virt/src/uart.cpp"
)

target_compile_definitions (
  micro-os-plus-iii-riscv-qemu-virt-board-interface 
  INTERFACE "SEMIHOST_TRAP_CHOSEN"
            "PORT_GREETING=\"µOS++ QEMU virt (RV64GC)\""
)

target_compile_options (
  micro-os-plus-iii-riscv-qemu-virt-board-interface 
  INTERFACE "-march=rv64imafdc_zicsr_zifencei"
            "-mabi=lp64d"
            "-mcmodel=medany"
)

target_link_options (
  micro-os-plus-iii-riscv-qemu-virt-board-interface 
  INTERFACE "-march=rv64imafdc_zicsr_zifencei"
            "-mabi=lp64d"
            "-mcmodel=medany"
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (micro-os-plus-iii-riscv-qemu-virt-board-interface)
endif ()

# -----------------------------------------------------------------------------
# Alias.

# https://cmake.org/cmake/help/v3.20/command/add_library.html#alias-libraries
add_library (
  micro-os-plus::iii-riscv-qemu-virt-board ALIAS micro-os-plus-iii-riscv-qemu-virt-board-interface
)
message (
  VERBOSE
  "> micro-os-plus::iii-riscv-qemu-virt-board -> micro-os-plus-iii-riscv-qemu-virt-board-interface"
)

add_library (
  micro-os-plus::riscv-qemu-virt-board ALIAS micro-os-plus-iii-riscv-qemu-virt-board-interface
)
message (
  VERBOSE
  "> micro-os-plus::riscv-qemu-virt-board -> micro-os-plus-iii-riscv-qemu-virt-board-interface"
)

# -----------------------------------------------------------------------------


# https://cmake.org/cmake/help/v3.20/command/add_library.html?highlight=interface#interface-libraries
# Visibility keywords: PRIVATE applies to the target itself; INTERFACE passes
# properties up to targets that link against it; PUBLIC does both.
add_library (micro-os-plus-iii-riscv-qemu-virt32-board-interface INTERFACE EXCLUDE_FROM_ALL)

target_include_directories (
  micro-os-plus-iii-riscv-qemu-virt32-board-interface 
  INTERFACE "qemu/virt/include"
)

target_sources (
  micro-os-plus-iii-riscv-qemu-virt32-board-interface
  INTERFACE "qemu/virt/src/board.cpp"
            "qemu/virt/src/led.cpp"
            "qemu/virt/src/uart.cpp"
)

target_compile_definitions (
  micro-os-plus-iii-riscv-qemu-virt32-board-interface 
  INTERFACE "SEMIHOST_TRAP_CHOSEN"
            "PORT_GREETING=\"µOS++ QEMU virt (RV32IMAC, Hazard3 code)\""
)

target_compile_options (
  micro-os-plus-iii-riscv-qemu-virt32-board-interface 
  INTERFACE "-march=rv32ima_zicsr_zifencei_zba_zbb_zbs_zbkb_zca_zcb_zcmp"
            "-mabi=ilp32"
            "-mcmodel=medany"
)

target_link_options (
  micro-os-plus-iii-riscv-qemu-virt32-board-interface 
  INTERFACE "-march=rv32ima_zicsr_zifencei_zba_zbb_zbs_zbkb_zca_zcb_zcmp"
            "-mabi=ilp32"
            "-mcmodel=medany"
            "-march=rv32imc_zicsr_zifencei"
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (micro-os-plus-iii-riscv-qemu-virt32-board-interface)
endif ()

# -----------------------------------------------------------------------------
# Alias.

# https://cmake.org/cmake/help/v3.20/command/add_library.html#alias-libraries
add_library (
  micro-os-plus::iii-riscv-qemu-virt32-board ALIAS micro-os-plus-iii-riscv-qemu-virt32-board-interface
)
message (
  VERBOSE
  "> micro-os-plus::iii-riscv-qemu-virt32-board -> micro-os-plus-iii-riscv-qemu-virt32-board-interface"
)

add_library (
  micro-os-plus::riscv-qemu-virt32-board ALIAS micro-os-plus-iii-riscv-qemu-virt32-board-interface
)
message (
  VERBOSE
  "> micro-os-plus::riscv-qemu-virt32-board -> micro-os-plus-iii-riscv-qemu-virt32-board-interface"
)

# -----------------------------------------------------------------------------


# https://cmake.org/cmake/help/v3.20/command/add_library.html?highlight=interface#interface-libraries
# Visibility keywords: PRIVATE applies to the target itself; INTERFACE passes
# properties up to targets that link against it; PUBLIC does both.
add_library (micro-os-plus-iii-riscv-interface INTERFACE EXCLUDE_FROM_ALL)

target_sources (
  micro-os-plus-iii-riscv-interface
  INTERFACE "src/startup.S"
            "src/trap.S"
            "src/trap.cpp"
            "src/startup.cpp"
            "src/trace.cpp"
            "src/syscalls.c"
            "src/syscalls-time.cpp"
            "src/mmu.cpp"
            "src/soft-irq.cpp"
            "src/semihosting-exit.cpp"
            "src/rtos/os-core.cpp"
)

target_link_libraries (
  micro-os-plus-iii-riscv-interface 
  INTERFACE "micro-os-plus::iii-riscv-common"
            "micro-os-plus::iii-rtos"
            "micro-os-plus::test-support"
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (micro-os-plus-iii-riscv-interface)
endif ()

# -----------------------------------------------------------------------------
# Alias.

# https://cmake.org/cmake/help/v3.20/command/add_library.html#alias-libraries
add_library (
  micro-os-plus::iii-riscv ALIAS micro-os-plus-iii-riscv-interface
)
message (
  VERBOSE
  "> micro-os-plus::iii-riscv -> micro-os-plus-iii-riscv-interface"
)

add_library (
  micro-os-plus::riscv ALIAS micro-os-plus-iii-riscv-interface
)
message (
  VERBOSE
  "> micro-os-plus::riscv -> micro-os-plus-iii-riscv-interface"
)

# -----------------------------------------------------------------------------


# https://cmake.org/cmake/help/v3.20/command/add_library.html?highlight=interface#interface-libraries
# Visibility keywords: PRIVATE applies to the target itself; INTERFACE passes
# properties up to targets that link against it; PUBLIC does both.
add_library (micro-os-plus-iii-riscv-bare-interface INTERFACE EXCLUDE_FROM_ALL)

target_include_directories (
  micro-os-plus-iii-riscv-bare-interface 
  INTERFACE "${CMAKE_SOURCE_DIR}/smp-support/include"
)

target_sources (
  micro-os-plus-iii-riscv-bare-interface
  INTERFACE "src/startup.S"
            "src/trap.S"
            "src/bare/runtime.cpp"
)

target_link_libraries (
  micro-os-plus-iii-riscv-bare-interface 
  INTERFACE "micro-os-plus::iii-riscv-common"
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (micro-os-plus-iii-riscv-bare-interface)
endif ()

# -----------------------------------------------------------------------------
# Alias.

# https://cmake.org/cmake/help/v3.20/command/add_library.html#alias-libraries
add_library (
  micro-os-plus::iii-riscv-bare ALIAS micro-os-plus-iii-riscv-bare-interface
)
message (
  VERBOSE
  "> micro-os-plus::iii-riscv-bare -> micro-os-plus-iii-riscv-bare-interface"
)

add_library (
  micro-os-plus::riscv-bare ALIAS micro-os-plus-iii-riscv-bare-interface
)
message (
  VERBOSE
  "> micro-os-plus::riscv-bare -> micro-os-plus-iii-riscv-bare-interface"
)

# -----------------------------------------------------------------------------


# https://cmake.org/cmake/help/v3.20/command/add_library.html?highlight=interface#interface-libraries
# Visibility keywords: PRIVATE applies to the target itself; INTERFACE passes
# properties up to targets that link against it; PUBLIC does both.
add_library (micro-os-plus-iii-riscv-qemu-virt-interface INTERFACE EXCLUDE_FROM_ALL)

target_link_options (
  micro-os-plus-iii-riscv-qemu-virt-interface 
  INTERFACE "-T${CMAKE_CURRENT_SOURCE_DIR}/qemu/virt/linker.ld"
)

target_link_libraries (
  micro-os-plus-iii-riscv-qemu-virt-interface 
  INTERFACE "micro-os-plus::riscv"
            "micro-os-plus::iii-riscv-qemu-virt-board"
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (micro-os-plus-iii-riscv-qemu-virt-interface)
endif ()

# -----------------------------------------------------------------------------
# Alias.

# https://cmake.org/cmake/help/v3.20/command/add_library.html#alias-libraries
add_library (
  micro-os-plus::iii-riscv-qemu-virt ALIAS micro-os-plus-iii-riscv-qemu-virt-interface
)
message (
  VERBOSE
  "> micro-os-plus::iii-riscv-qemu-virt -> micro-os-plus-iii-riscv-qemu-virt-interface"
)

add_library (
  micro-os-plus::riscv-qemu-virt ALIAS micro-os-plus-iii-riscv-qemu-virt-interface
)
message (
  VERBOSE
  "> micro-os-plus::riscv-qemu-virt -> micro-os-plus-iii-riscv-qemu-virt-interface"
)

# -----------------------------------------------------------------------------


# https://cmake.org/cmake/help/v3.20/command/add_library.html?highlight=interface#interface-libraries
# Visibility keywords: PRIVATE applies to the target itself; INTERFACE passes
# properties up to targets that link against it; PUBLIC does both.
add_library (micro-os-plus-iii-riscv-qemu-virt32-interface INTERFACE EXCLUDE_FROM_ALL)

target_link_options (
  micro-os-plus-iii-riscv-qemu-virt32-interface 
  INTERFACE "-T${CMAKE_CURRENT_SOURCE_DIR}/qemu/virt/linker.ld"
)

target_link_libraries (
  micro-os-plus-iii-riscv-qemu-virt32-interface 
  INTERFACE "micro-os-plus::riscv"
            "micro-os-plus::iii-riscv-qemu-virt32-board"
)

if (COMMAND xpack_display_target_lists)
  xpack_display_target_lists (micro-os-plus-iii-riscv-qemu-virt32-interface)
endif ()

# -----------------------------------------------------------------------------
# Alias.

# https://cmake.org/cmake/help/v3.20/command/add_library.html#alias-libraries
add_library (
  micro-os-plus::iii-riscv-qemu-virt32 ALIAS micro-os-plus-iii-riscv-qemu-virt32-interface
)
message (
  VERBOSE
  "> micro-os-plus::iii-riscv-qemu-virt32 -> micro-os-plus-iii-riscv-qemu-virt32-interface"
)

add_library (
  micro-os-plus::riscv-qemu-virt32 ALIAS micro-os-plus-iii-riscv-qemu-virt32-interface
)
message (
  VERBOSE
  "> micro-os-plus::riscv-qemu-virt32 -> micro-os-plus-iii-riscv-qemu-virt32-interface"
)

# -----------------------------------------------------------------------------
