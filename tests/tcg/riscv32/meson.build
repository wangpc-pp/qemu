# SPDX-License-Identifier: GPL-2.0-or-later

subdir('system')

if 'qemu-riscv32' in emulators
  tcg_tests += {
    'riscv32-linux-user': {
      'cc': 'riscv64-linux-gnu-gcc',
      'cc_dockerfile': 'debian-all-test-cross',
      'folder': 'riscv32',
      'gdb_arch': 'riscv32',
      'qemu': emulators['qemu-riscv32'],
      'tests': [{
        'test-zvmatch.S': {
          'cflags': ['-march=rv32gcv', '-mabi=ilp32', '-nostdlib', '-Wl,-e,_start'],
          'qemu_args': ['-cpu', 'max,vlen=128,zvmatch=true,rvv_ma_all_1s=true,rvv_ta_all_1s=true'],
        },
      }, {
        'test-zvmatch.S': {
          'test_name': 'test-zvmatch-vlen256',
          'qemu_args': ['-cpu', 'max,vlen=256,zvmatch=true,rvv_ma_all_1s=true,rvv_ta_all_1s=true'],
        },
      }, {
        'test-zvmatch.S': {
          'test_name': 'test-zvmatch-vlen512',
          'qemu_args': ['-cpu', 'max,vlen=512,zvmatch=true,rvv_ma_all_1s=true,rvv_ta_all_1s=true'],
        },
      }],
    },
  }
endif
