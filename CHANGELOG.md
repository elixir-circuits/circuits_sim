# Changelog

## v0.2.0

This release adds Kino support for visualizing simulated devices in Livebook.
Custom device implementations need updating for the `render/1` rename.

* Breaking changes
  * Rename the device `render/1` callback to `snapshot/1`. It now returns the
    device struct, which implements `String.Chars` for text output. (@tverlaan)
  * Require Elixir 1.15 or later

* Changes
  * Add `Kino.Render` support for devices and `CircuitsSim.Kino` widgets, plus
    a Livebook notebook to try them out. `kino` is an optional dependency.
    (@tverlaan)
  * Allow devices to be created with function calls for easier prototyping
    (@tverlaan)
  * Allow handles returned by `Circuits.*` to be reused with CircuitsSim
    (@tverlaan)
  * Fix typespecs and credo warnings (@tverlaan)

## v0.1.2

* Changes
  * Support I2C devices returning errors and add experimental support for this
    on the SHT4X
  * Fix `I2CServer.send_message/1` with `SimpleI2CDevice` (@bithium)

## v0.1.1

* Changes
  * Fix warning when creating input GPIOs. (@pojiro)
  * Fix Elixir 1.17 warnings

## v0.1.0

Initial release
