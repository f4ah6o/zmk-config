# zmk-config

ZMK firmware configuration for the `ambi` shield on the `seeeduino_xiao_ble` board.

## Build configuration

[build.yaml](build.yaml) selects the board and shield, enables ZMK Studio and includes the `studio-rpc-usb-uart` snippet. Review [config](config/) and [boards](boards/) before changing the build matrix.

When using a firmware artifact, verify that its board and shield match your hardware before flashing.
