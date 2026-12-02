# -----------------------------------------------------------------------------
# DO NOT EDIT! Automatically generated from template file:
# xcdl-package.jsonc
#
# This file is part of the µOS++ project (https://micro-os-plus.github.io/).
# Copyright (c) 2022-2026 Liviu Ionescu. All rights reserved.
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
# `subdir('xpacks/@micro-os-plus/micro-os-plus-iii-riscv')`
#
# This creates dependencies that can be linked to a target with:
#
# `dependencies: [micro_os_plus_iii_riscv_common_dependency],`
# `dependencies: [micro_os_plus_iii_riscv_qemu_virt_board_dependency],`
# `dependencies: [micro_os_plus_iii_riscv_qemu_virt32_board_dependency],`
# `dependencies: [micro_os_plus_iii_riscv_dependency],`
# `dependencies: [micro_os_plus_iii_riscv_bare_dependency],`
# `dependencies: [micro_os_plus_iii_riscv_qemu_virt_dependency],`
# `dependencies: [micro_os_plus_iii_riscv_qemu_virt32_dependency],`

# Note: the Meson configuration is provided only as a proof of concept;
# for production it might need some refinements.

# -----------------------------------------------------------------------------

# A source code library with the µOS++ III RISC-V port (RV64/RV32, machine mode, one hart or SMP).
message('Processing xpm package @micro-os-plus/micro-os-plus-iii-riscv...')

# -----------------------------------------------------------------------------

# Meson's DSL does not provide introspection methods on dependency objects
# to retrieve their properties after creation. The `_local_*` variables
# therefore serve a dual purpose: populating the dependency object and
# iterating over its components for the `message()` calls at the end.

_local_compile_args = [] # Common C/C++ args.
_local_compile_c_args = [] # C only args.
_local_compile_cpp_args = [] # C++ only args.
_local_include_directories = []
_local_sources = []
_local_compile_definitions = []
_local_dependencies = []
_local_link_args = []
_local_link_with = []

_local_include_directories += [
  'include',
]

_local_link_args += [
  'LINKER:--no-warn-rwx-segments',
]

# https://mesonbuild.com/Reference-manual_functions.html#declare_dependency
micro_os_plus_iii_riscv_common_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus_iii_riscv_common_dependency_compile_c_args = _local_compile_c_args
micro_os_plus_iii_riscv_common_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus_iii_riscv_common_dependency')

# -----------------------------------------------------------------------------

_local_compile_args = [] # Common C/C++ args.
_local_compile_c_args = [] # C only args.
_local_compile_cpp_args = [] # C++ only args.
_local_include_directories = []
_local_sources = []
_local_compile_definitions = []
_local_dependencies = []
_local_link_args = []
_local_link_with = []

_local_include_directories += [
  'qemu/virt/include',
]

_local_sources += [
  'qemu/virt/src/board.cpp',
  'qemu/virt/src/led.cpp',
  'qemu/virt/src/uart.cpp',
]

_local_compile_definitions += [
  '-DSEMIHOST_TRAP_CHOSEN',
  '-DPORT_GREETING=\"µOS++ QEMU virt (RV64GC)\"',
]

_local_compile_args += [
  '-march=rv64imafdc_zicsr_zifencei',
  '-mabi=lp64d',
  '-mcmodel=medany',
]

_local_link_args += [
  '-march=rv64imafdc_zicsr_zifencei',
  '-mabi=lp64d',
  '-mcmodel=medany',
]

# https://mesonbuild.com/Reference-manual_functions.html#declare_dependency
micro_os_plus_iii_riscv_qemu_virt_board_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus_iii_riscv_qemu_virt_board_dependency_compile_c_args = _local_compile_c_args
micro_os_plus_iii_riscv_qemu_virt_board_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus_iii_riscv_qemu_virt_board_dependency')

# -----------------------------------------------------------------------------
# Alias.

micro_os_plus::riscv_qemu_virt32_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus::riscv_qemu_virt32_dependency_compile_c_args = _local_compile_c_args
micro_os_plus::riscv_qemu_virt32_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus::riscv_qemu_virt32_dependency')

# -----------------------------------------------------------------------------

_local_compile_args = [] # Common C/C++ args.
_local_compile_c_args = [] # C only args.
_local_compile_cpp_args = [] # C++ only args.
_local_include_directories = []
_local_sources = []
_local_compile_definitions = []
_local_dependencies = []
_local_link_args = []
_local_link_with = []

_local_include_directories += [
  'qemu/virt/include',
]

_local_sources += [
  'qemu/virt/src/board.cpp',
  'qemu/virt/src/led.cpp',
  'qemu/virt/src/uart.cpp',
]

_local_compile_definitions += [
  '-DSEMIHOST_TRAP_CHOSEN',
  '-DPORT_GREETING=\"µOS++ QEMU virt (RV32IMAC, Hazard3 code)\"',
]

_local_compile_args += [
  '-march=rv32ima_zicsr_zifencei_zba_zbb_zbs_zbkb_zca_zcb_zcmp',
  '-mabi=ilp32',
  '-mcmodel=medany',
]

_local_link_args += [
  '-march=rv32ima_zicsr_zifencei_zba_zbb_zbs_zbkb_zca_zcb_zcmp',
  '-mabi=ilp32',
  '-mcmodel=medany',
  '-march=rv32imc_zicsr_zifencei',
]

# https://mesonbuild.com/Reference-manual_functions.html#declare_dependency
micro_os_plus_iii_riscv_qemu_virt32_board_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus_iii_riscv_qemu_virt32_board_dependency_compile_c_args = _local_compile_c_args
micro_os_plus_iii_riscv_qemu_virt32_board_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus_iii_riscv_qemu_virt32_board_dependency')

# -----------------------------------------------------------------------------
# Alias.

micro_os_plus::riscv_qemu_virt32_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus::riscv_qemu_virt32_dependency_compile_c_args = _local_compile_c_args
micro_os_plus::riscv_qemu_virt32_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus::riscv_qemu_virt32_dependency')

# -----------------------------------------------------------------------------

_local_compile_args = [] # Common C/C++ args.
_local_compile_c_args = [] # C only args.
_local_compile_cpp_args = [] # C++ only args.
_local_include_directories = []
_local_sources = []
_local_compile_definitions = []
_local_dependencies = []
_local_link_args = []
_local_link_with = []

_local_sources += [
  'src/startup.S',
  'src/trap.S',
  'src/trap.cpp',
  'src/startup.cpp',
  'src/trace.cpp',
  'src/syscalls.c',
  'src/syscalls-time.cpp',
  'src/mmu.cpp',
  'src/soft-irq.cpp',
  'src/semihosting-exit.cpp',
  'src/rtos/os-core.cpp',
]

# The dependencies are single objects; enclose them in brackets,
# to append them as elements of the list.
_local_dependencies += [
  micro_os_plus_iii_riscv_common_dependency,
  micro_os_plus_iii_core_dependency,
  micro_os_plus_test_support_dependency,
]

# The dependencies' C/C++ args are lists; add them without brackets,
# to concatenate their elements rather than nest the lists.
_local_compile_c_args += micro_os_plus_iii_riscv_common_dependency_compile_c_args
_local_compile_cpp_args += micro_os_plus_iii_riscv_common_dependency_compile_cpp_args
_local_compile_c_args += micro_os_plus_iii_core_dependency_compile_c_args
_local_compile_cpp_args += micro_os_plus_iii_core_dependency_compile_cpp_args
_local_compile_c_args += micro_os_plus_test_support_dependency_compile_c_args
_local_compile_cpp_args += micro_os_plus_test_support_dependency_compile_cpp_args

# https://mesonbuild.com/Reference-manual_functions.html#declare_dependency
micro_os_plus_iii_riscv_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus_iii_riscv_dependency_compile_c_args = _local_compile_c_args
micro_os_plus_iii_riscv_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus_iii_riscv_dependency')

# -----------------------------------------------------------------------------
# Alias.

micro_os_plus::riscv_qemu_virt32_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus::riscv_qemu_virt32_dependency_compile_c_args = _local_compile_c_args
micro_os_plus::riscv_qemu_virt32_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus::riscv_qemu_virt32_dependency')

# -----------------------------------------------------------------------------

_local_compile_args = [] # Common C/C++ args.
_local_compile_c_args = [] # C only args.
_local_compile_cpp_args = [] # C++ only args.
_local_include_directories = []
_local_sources = []
_local_compile_definitions = []
_local_dependencies = []
_local_link_args = []
_local_link_with = []

_local_include_directories += [
  '${CMAKE_SOURCE_DIR}/smp-support/include',
]

_local_sources += [
  'src/startup.S',
  'src/trap.S',
  'src/bare/runtime.cpp',
]

# The dependencies are single objects; enclose them in brackets,
# to append them as elements of the list.
_local_dependencies += [
  micro_os_plus_iii_riscv_common_dependency,
]

# The dependencies' C/C++ args are lists; add them without brackets,
# to concatenate their elements rather than nest the lists.
_local_compile_c_args += micro_os_plus_iii_riscv_common_dependency_compile_c_args
_local_compile_cpp_args += micro_os_plus_iii_riscv_common_dependency_compile_cpp_args

# https://mesonbuild.com/Reference-manual_functions.html#declare_dependency
micro_os_plus_iii_riscv_bare_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus_iii_riscv_bare_dependency_compile_c_args = _local_compile_c_args
micro_os_plus_iii_riscv_bare_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus_iii_riscv_bare_dependency')

# -----------------------------------------------------------------------------
# Alias.

micro_os_plus::riscv_qemu_virt32_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus::riscv_qemu_virt32_dependency_compile_c_args = _local_compile_c_args
micro_os_plus::riscv_qemu_virt32_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus::riscv_qemu_virt32_dependency')

# -----------------------------------------------------------------------------

_local_compile_args = [] # Common C/C++ args.
_local_compile_c_args = [] # C only args.
_local_compile_cpp_args = [] # C++ only args.
_local_include_directories = []
_local_sources = []
_local_compile_definitions = []
_local_dependencies = []
_local_link_args = []
_local_link_with = []

_local_link_args += [
  '-T${CMAKE_CURRENT_SOURCE_DIR}/qemu/virt/linker.ld',
]

# The dependencies are single objects; enclose them in brackets,
# to append them as elements of the list.
_local_dependencies += [
  micro_os_plus_riscv_dependency,
  micro_os_plus_iii_riscv_qemu_virt_board_dependency,
]

# The dependencies' C/C++ args are lists; add them without brackets,
# to concatenate their elements rather than nest the lists.
_local_compile_c_args += micro_os_plus_riscv_dependency_compile_c_args
_local_compile_cpp_args += micro_os_plus_riscv_dependency_compile_cpp_args
_local_compile_c_args += micro_os_plus_iii_riscv_qemu_virt_board_dependency_compile_c_args
_local_compile_cpp_args += micro_os_plus_iii_riscv_qemu_virt_board_dependency_compile_cpp_args

# https://mesonbuild.com/Reference-manual_functions.html#declare_dependency
micro_os_plus_iii_riscv_qemu_virt_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus_iii_riscv_qemu_virt_dependency_compile_c_args = _local_compile_c_args
micro_os_plus_iii_riscv_qemu_virt_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus_iii_riscv_qemu_virt_dependency')

# -----------------------------------------------------------------------------
# Alias.

micro_os_plus::riscv_qemu_virt32_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus::riscv_qemu_virt32_dependency_compile_c_args = _local_compile_c_args
micro_os_plus::riscv_qemu_virt32_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus::riscv_qemu_virt32_dependency')

# -----------------------------------------------------------------------------

_local_compile_args = [] # Common C/C++ args.
_local_compile_c_args = [] # C only args.
_local_compile_cpp_args = [] # C++ only args.
_local_include_directories = []
_local_sources = []
_local_compile_definitions = []
_local_dependencies = []
_local_link_args = []
_local_link_with = []

_local_link_args += [
  '-T${CMAKE_CURRENT_SOURCE_DIR}/qemu/virt/linker.ld',
]

# The dependencies are single objects; enclose them in brackets,
# to append them as elements of the list.
_local_dependencies += [
  micro_os_plus_riscv_dependency,
  micro_os_plus_iii_riscv_qemu_virt32_board_dependency,
]

# The dependencies' C/C++ args are lists; add them without brackets,
# to concatenate their elements rather than nest the lists.
_local_compile_c_args += micro_os_plus_riscv_dependency_compile_c_args
_local_compile_cpp_args += micro_os_plus_riscv_dependency_compile_cpp_args
_local_compile_c_args += micro_os_plus_iii_riscv_qemu_virt32_board_dependency_compile_c_args
_local_compile_cpp_args += micro_os_plus_iii_riscv_qemu_virt32_board_dependency_compile_cpp_args

# https://mesonbuild.com/Reference-manual_functions.html#declare_dependency
micro_os_plus_iii_riscv_qemu_virt32_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus_iii_riscv_qemu_virt32_dependency_compile_c_args = _local_compile_c_args
micro_os_plus_iii_riscv_qemu_virt32_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus_iii_riscv_qemu_virt32_dependency')

# -----------------------------------------------------------------------------
# Alias.

micro_os_plus::riscv_qemu_virt32_dependency = declare_dependency(
  include_directories: include_directories(_local_include_directories),
  compile_args: _local_compile_args,
  sources: files(_local_sources),
  dependencies: _local_dependencies,
  link_args: _local_link_args,
  link_with: _local_link_with,
)

# Meson dependencies cannot differentiate between C and C++ compile args;
# they are therefore exposed as separate variables alongside the dependency.
micro_os_plus::riscv_qemu_virt32_dependency_compile_c_args = _local_compile_c_args
micro_os_plus::riscv_qemu_virt32_dependency_compile_cpp_args = _local_compile_cpp_args

foreach name : _local_include_directories
  message('+ -I ' + name)
endforeach
foreach name : _local_sources + _local_compile_definitions + _local_compile_args + _local_compile_c_args + _local_compile_cpp_args + _local_link_args
  message('+ ' + name)
endforeach
message('> micro_os_plus::riscv_qemu_virt32_dependency')

# -----------------------------------------------------------------------------
