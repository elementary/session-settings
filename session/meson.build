fallback_session = get_option('fallback-session')

wayland_session_components = [
  'gala-wayland',
  gsd_components
]

wayland_session_configuration = configuration_data()
wayland_session_configuration.set('FALLBACK_SESSION', fallback_session)
wayland_session_configuration.set('SESSION_COMPONENTS', ';'.join(wayland_session_components))

configure_file(
  input: 'pantheon-wayland.session.in',
  output: '@BASENAME@',
  configuration: wayland_session_configuration,
  install_dir: datadir / 'gnome-session' / 'sessions'
)
