# Containerized Pipewire

This is a snapped version of Pipewire, useful for Ubuntu Core. It requires
snapd with support for the `pipewire`, `pulseaudio`, `audio-playback`, and
`audio-record` interfaces.

The PipeWire, manager, and PulseAudio compatibility sockets are bound directly
in the host user runtime directory (`/run/user/$SNAP_UID`) by the daemons.
Socket activation is intentionally not used: PipeWire must bind the sockets
itself so its runtime directory and the socket paths match. The snap's
`pipewire` slot grants the required AppArmor access to these host paths.
