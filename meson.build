project('pdf-compress', 'c')

gtk_dep = dependency('gtk+-3.0')
threads_dep = dependency('threads')

executable('pdf-compress',
           'pdf-compress.c',
           dependencies: [gtk_dep,threads_dep],
           install: true)

install_data('data/pdf-compress.desktop', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/applications')
install_data('data/icons/16.png', rename : 'pdf-compress.png', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/icons/hicolor/16x16/apps')
install_data('data/icons/24.png', rename : 'pdf-compress.png', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/icons/hicolor/24x24/apps')
install_data('data/icons/32.png', rename : 'pdf-compress.png', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/icons/hicolor/32x32/apps')
install_data('data/icons/48.png', rename : 'pdf-compress.png', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/icons/hicolor/48x48/apps')
install_data('data/icons/64.png', rename : 'pdf-compress.png', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/icons/hicolor/64x64/apps')
install_data('data/icons/96.png', rename : 'pdf-compress.png', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/icons/hicolor/96x96/apps')
install_data('data/icons/128.png', rename : 'pdf-compress.png', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/icons/hicolor/128x128/apps')
install_data('data/icons/256.png', rename : 'pdf-compress.png', install_mode : 'rw-r--r--', install_dir: get_option('prefix') / 'share/icons/hicolor/256x256/apps')
