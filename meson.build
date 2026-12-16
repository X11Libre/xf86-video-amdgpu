project(
  'xf86-video-amdgpu',
  'c',
  version: '25.1.3-rc2',
  license: 'MIT',
  meson_version: '>=0.59.0',
  default_options: ['warning_level=1']
)

# Dependencies
xorg_dep = dependency('xorg-server', version: '>=25.0.0', required: true)
xproto_dep = dependency('xproto', required: true)
fontsproto_dep = dependency('fontsproto', required: true)
xf86driproto_dep = dependency('xf86driproto', required: true)
randrproto_dep = dependency('randrproto', required: true)
renderproto_dep = dependency('renderproto', required: true)
videoproto_dep = dependency('videoproto', required: true)
xextproto_dep = dependency('xextproto', version: '>=7.1', required: true)
libdrm_dep = dependency('libdrm', version: '>=2.4.104', required: true)
libdrm_amdgpu_dep = dependency('libdrm_amdgpu', version: '>=2.4.104', required: true)
gbm_dep = dependency('gbm', required: true)

# Optional dependencies
libudev_dep = dependency('libudev', required: get_option('udev'))
libgl_dep = dependency('gl', required: true)

# Configurable directories
moduledir = join_paths(get_option('libdir'), get_option('moduledir'))
configdir = join_paths(get_option('prefix'), get_option('configdir'))

cc = meson.get_compiler('c')
have_gbm_bo_use_linear = cc.has_header_symbol('gbm.h', 'GBM_BO_USE_LINEAR')
have_gbm_bo_use_front_rendering = cc.has_header_symbol('gbm.h', 'GBM_BO_USE_FRONT_RENDERING')
xorg_include = xorg_dep.get_variable(pkgconfig: 'sdkdir')
have_fbGlyphs = cc.has_header('fbpict.h', args: ['-I' + xorg_include])
have_dri3_h = cc.has_header('dri3.h', args: ['-I' + xorg_include])
have_regionduplicate = cc.has_header('regionstr.h', args: ['-I' + xorg_include])
have_xf86CursorResetCursor = cc.has_header('xf86Cursor.h', args: ['-I' + xorg_include])
have_misyncshm = cc.has_header('misyncshm.h', args: ['-I' + xorg_include])

# eventfd for DRI3 sync objects: from libc, or from epoll-shim (DragonFly)
eventfd_dep = []
have_eventfd = cc.has_header('sys/eventfd.h')
if not have_eventfd
  epoll_shim_dep = dependency('epoll-shim', required: false)
  if epoll_shim_dep.found() and cc.has_header('sys/eventfd.h', dependencies: epoll_shim_dep)
    have_eventfd = true
    eventfd_dep = epoll_shim_dep
  endif
endif
if not have_eventfd
  warning('sys/eventfd.h not found, building without DRI3 sync objects')
endif

# Newer libdrm functions; the features that use them are left out without
have_blob_iter = cc.has_function('drmModeFormatModifierBlobIterNext', dependencies: libdrm_dep)
have_syncobj_eventfd = cc.has_function('drmSyncobjEventfd', dependencies: libdrm_dep)
if have_eventfd and not have_syncobj_eventfd
  warning('libdrm lacks drmSyncobjEventfd (2.4.116), building without DRI3 sync objects')
endif

# Config header
version = meson.project_version()
# Keep a pre-release suffix such as "-rc1" out of the integer versions.
version_number = version.split('-')[0]
version_suffix = version.replace(version_number, '')
varr = version_number.split('.')
major_version = varr[0]
minor_version = varr[1]
micro_version = varr[2]
config_h = configuration_data()
config_h.set('HAVE_DRI3_H', have_dri3_h ? 1 : 0)
config_h.set('HAVE_MISYNCSHM_H', have_misyncshm ? 1 : 0)
config_h.set('HAVE_FBGLYPHS', have_fbGlyphs ? 1 : 0)
config_h.set('HAVE_GBM_BO_USE_FRONT_RENDERING', have_gbm_bo_use_front_rendering ? 1 : 0)
config_h.set('HAVE_GBM_BO_USE_LINEAR', have_gbm_bo_use_linear ? 1 : 0)
config_h.set('HAVE_LIBUDEV', libudev_dep.found() ? 1 : 0)
config_h.set('HAVE_SYS_EVENTFD_H', have_eventfd ? 1 : false)
config_h.set('HAVE_DRI3_SYNCOBJ', have_eventfd and have_syncobj_eventfd ? 1 : false)
config_h.set('HAVE_DRMMODEFORMATMODIFIERBLOBITERNEXT', have_blob_iter ? 1 : false)
config_h.set('HAVE_REGIONDUPLICATE', have_regionduplicate ? 1 : 0)
config_h.set('HAVE_XF86_CURSOR_RESET_CURSOR', have_xf86CursorResetCursor ? 1 : 0)
config_h.set('PACKAGE_NAME', meson.project_name())
config_h.set('PACKAGE_VERSION', version)
config_h.set('PACKAGE_VERSION_MAJOR', major_version)
config_h.set('PACKAGE_VERSION_MINOR', minor_version)
config_h.set('PACKAGE_VERSION_PATCHLEVEL', micro_version)
config_h.set_quoted('PACKAGE_VERSION_SUFFIX', version_suffix)
configure_file(
  output: 'config.h',
  configuration: config_h
)

subdir('src')
subdir('man')
subdir('conf')
subdir('test')

summary({
  'prefix': get_option('prefix'),
  'exec_prefix': get_option('prefix'),
  'libdir': get_option('libdir'),
  'includedir': get_option('includedir'),
  'configdir': configdir,
  'moduledir': moduledir,
  'CFLAGS': meson.get_compiler('c').get_supported_arguments(['-Wall']),
  'LIBUDEV': libudev_dep,
}, section: 'Configuration')
