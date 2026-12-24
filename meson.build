project('pygtide', 'c', 'fortran',
  version : '0.8',
  license : 'MPL-2.0',
  meson_version : '>=1.1.0',
  default_options : ['warning_level=1', 'buildtype=release'],
)

py = import('python').find_installation(pure : false)

incdir_numpy = run_command(py,
  ['-c', 'import numpy; print(numpy.get_include())'],
  check : true
).stdout().strip()
incdir_f2py = run_command(py,
  ['-c', 'import numpy.f2py; print(numpy.f2py.get_include())'],
  check : true
).stdout().strip()

# f2py writes the C module and the Fortran wrappers of the module variables into the
# build directory. It names the second file only if there is something to wrap, which is
# the case here; etpred.f90 has no fixed-form part, so no etpred-f2pywrappers.f is needed.
wrappers = custom_target('etpred-wrappers',
  input : 'src/etpred.f90',
  output : ['etpredmodule.c', 'etpred-f2pywrappers2.f90'],
  command : [py, '-m', 'numpy.f2py', '@INPUT@', '-m', 'etpred', '--lower',
             '--build-dir', '@OUTDIR@'],
)

# The Fortran wrappers use the modules of etpred.f90, so they are one target with it.
py.extension_module('etpred',
  ['src/etpred.f90', wrappers, incdir_f2py / 'fortranobject.c'],
  include_directories : include_directories(incdir_numpy, incdir_f2py),
  fortran_args : ['-std=legacy', '-w'],
  dependencies : py.dependency(),
  install : true,
)

py.install_sources(
  'pygtide/__init__.py',
  'pygtide/core.py',
  'pygtide/tests.py',
  'pygtide/update_etpred_data.py',
  subdir : 'pygtide',
)

install_subdir('pygtide/commdat',
  install_dir : py.get_install_dir() / 'pygtide',
)
