subdir('system')

tests = []

# Multi arch tests
tests += tcg_tests['multiarch-linux-user']['tests']

tests += {
  'noexec.c': {},
  'test-aes.c': {'qemu_args': ['-cpu', 'rv64,zk=on']},
  'test-div.c': {},
  'test-fcvtmod.c': {
    'cflags': ['-march=rv64imafdc'],
    'qemu_args': ['-cpu', 'rv64,d=true,zfa=true'],
  },
  'test-noc.S': {
    'cflags': ['-nostdlib'],
    'qemu_args': ['-cpu', 'rv64,c=false'],
  },
  'test-zvmatch.c': {
    'cflags': ['-march=rv64gcv'],
    'qemu_args': ['-cpu', 'max,vlen=128,zvmatch=true,rvv_ma_all_1s=true,rvv_ta_all_1s=true'],
  },
}

tests += {
  'test-zvmatch.c': {
    'test_name': 'test-zvmatch-vlen256',
    'qemu_args': ['-cpu', 'max,vlen=256,zvmatch=true,rvv_ma_all_1s=true,rvv_ta_all_1s=true'],
  },
}

tests += {
  'test-zvmatch.c': {
    'test_name': 'test-zvmatch-vlen512',
    'qemu_args': ['-cpu', 'max,vlen=512,zvmatch=true,rvv_ma_all_1s=true,rvv_ta_all_1s=true'],
  },
}

if 'qemu-riscv64' in emulators
  tcg_tests += {
    'riscv64-linux-user': {
      'cc': 'riscv64-linux-gnu-gcc',
      'cc_alt': ['riscv64-redhat-linux-gnu-gcc'],
      'cc_dockerfile': 'debian-all-test-cross',
      'folder': 'riscv64',
      'gdb_arch': 'riscv64',
      'qemu': emulators['qemu-riscv64'],
      'tests': tests,
    }
  }
endif
