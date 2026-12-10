project(
    'mkl-service',
    ['c', 'cython'],
    version: run_command(
        find_program('python3', 'python'),
        ['-c', 'exec(open("mkl/_version.py").read()); print(__version__)'],
        check: true
    ).stdout().strip(),
    meson_version: '>=1.8.3',
    default_options: [
        'c_std=c11',
        'buildtype=release',
        # Version-specific extensions unless a build asks for abi3 with
        # -Dpython.allow_limited_api=true, as pyproject.toml's cp312 wheel does
        'python.allow_limited_api=false',
    ]
)

py = import('python').find_installation(pure: false)

# The Limited API version of the abi3 wheel, the [tool.gh-ci] abi3 version of
# pyproject.toml; not lower: before 3.12, Cython's method calls hold an extra
# reference that MKLMemory.realloc's reference check counts
limited_api = '3.12'

c_args = ['-DNDEBUG']
cmake_mkl_interface = 'lp64'

if get_option('ilp64')
    c_args += '-DMKL_ILP64'
    cmake_mkl_interface = 'ilp64'
endif

thread_dep = dependency('threads')

cc = meson.get_compiler('c')

atomics_args = []
if cc.get_id() == 'msvc'
    atomics_args += '/experimental:c11atomics'
endif

# checked to fail early if missing header
if not cc.has_header('stdatomic.h', args: atomics_args)
    error(
        'mkl-service requires a C compiler supporting C11 atomics',
        '(i.e., for Windows, Visual Studio 2022 17.5 or newer).'
    )
endif

# mkl-devel's CMake config is under <prefix>\Library on Windows, which CMake only
# finds through a Library\bin PATH entry: a conda env has one, a venv doesn't
mkl_cmake_prefix = []
if host_machine.system() == 'windows'
    mkl_cmake_prefix += '-DCMAKE_PREFIX_PATH=' + (py.get_path('data') / 'Library')
endif

mkl_dep = dependency('MKL', method: 'cmake',
    modules: ['MKL::MKL'],
    cmake_args: [
        '-DMKL_ARCH=intel64',
        '-DMKL_LINK=sdl',
        '-DMKL_INTERFACE=' + cmake_mkl_interface,
    ] + mkl_cmake_prefix,
    required: true
)

rpath_link_args = []
if host_machine.system() != 'windows'
    if host_machine.system() == 'darwin'
        origin = '@loader_path'
    else
        origin = '$ORIGIN'
    endif

    rpath_link_args = [
        '-Wl,-rpath,' + origin / '../..',
        '-Wl,-rpath,' + origin / '../../..',
    ]
endif

# C extension
py.extension_module(
    '_mklinit',
    sources: ['mkl/_mklinitmodule.c'],
    dependencies: [mkl_dep, thread_dep],
    c_args: c_args + ['-DUSING_MKL_RT'],
    link_args: rpath_link_args,
    install: true,
    limited_api: limited_api,
    subdir: 'mkl'
)

# Cython extensions
py.extension_module(
    '_py_mkl_service',
    sources: ['mkl/_py_mkl_service.pyx'],
    dependencies: [mkl_dep],
    c_args: c_args,
    link_args: rpath_link_args,
    install: true,
    limited_api: limited_api,
    subdir: 'mkl'
)

py.extension_module(
    '_mkl_memory',
    sources: ['mkl/_mkl_memory.pyx'],
    dependencies: [mkl_dep],
    c_args: c_args + atomics_args,
    link_args: rpath_link_args,
    install: true,
    limited_api: limited_api,
    subdir: 'mkl'
)


# Python sources
py.install_sources(
    [
        'mkl/__init__.py',
        'mkl/_init_helper.py',
        'mkl/_version.py',
    ],
    subdir: 'mkl'
)

py.install_sources(
    [
        'mkl/tests/test_mkl_memory.py',
        'mkl/tests/test_mkl_service.py',
    ],
    subdir: 'mkl/tests'
)
