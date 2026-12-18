# Changelog

## 0.5.1 - 2026-12-18

- The TUI detail screen now shows the model, serial number and OAK together with the network settings. The separate screen opened with `i` is gone.
- Long error messages in the TUI wrap at the terminal width instead of being cut off.

## 0.5.0 - 2026-12-18

- Added `info`: print the model, serial number and owner authentication key (OAK) of a device, as needed when registering it with Axis.
- The TUI shows the same information with `i` on the detail screen.

## 0.4.3 - 2026-11-11

- The TUI opens the selected device's web interface in the default browser with `o`, on the device list and the detail screen. It uses `open` on macOS, `xdg-open` on Linux and the URL handler on Windows.

## 0.4.2 - 2026-11-11

- The CLI password prompt now hides input with `golang.org/x/term` instead of the external `stty` command, so it also works where `stty` is unavailable, such as Windows.
- CI now also runs vet and tests on Windows.
- Releases now include Windows binaries for amd64 and arm64. Their file properties carry the version, copyright and an application manifest, embedded with go-winres.

## 0.4.1 - 2026-11-11

- Changed the TUI title to "axis-ip <version> by bellx2" so that it is not mistaken for the official AXIS IP Utility.
- The README now states that axis-ip is unofficial and not affiliated with Axis, and lists the trademarks it mentions.

## 0.4.0 - 2026-11-11

- Added Linux support. On Linux, discovery uses a pure Go mDNS querier that sends queries from an ephemeral port and receives unicast replies, so it needs neither avahi-daemon nor UDP 5353. macOS keeps using the system DNS-SD API.
- Releases now include statically linked Linux binaries for amd64 and arm64, with SHA-256 checksums.
- Added a CI workflow that runs vet and tests on macOS and Linux for every push to `main` and every pull request.
- The TUI title now reads "AXIS IP Utility <version> by Bellx2".

## 0.3.3 - 2026-11-11

- Added Homebrew installation (`brew install bellx2/tap/axis-ip`) to the README.
- Added a release workflow: pushing a `v*` tag tests the code, creates the GitHub release and updates the Homebrew formula.

## 0.3.2 - 2026-11-11

- Changed the module path to `github.com/bellx2/axis-ip` so the tool can be installed with `go install github.com/bellx2/axis-ip@latest`.
- Added an MIT license.

## 0.3.1 - 2026-11-11

- The TUI device list now sizes the table to the number of devices instead of stretching it to the terminal height. It scrolls only when the devices do not fit.

## 0.3.0 - 2026-11-11

- Renamed the project and command from `axisip` to `axis-ip`. Build with `go build -o axis-ip .` and run `axis-ip` instead of `axisip`.

## 0.2.1 - 2026-11-11

- Switched all comments, messages, UI text and documentation to English for the open-source release.

## 0.2.0 - 2026-11-11

- Added a TUI. Running `axisip` with no arguments (or `axisip tui`) lets you scan, view `getNetworkInfo` and change IPv4 settings from one screen. It runs the same pre-write checks as `set`.
- Added Bubble Tea, Bubbles and Lip Gloss as dependencies.

## 0.1.0 - 2026-11-11

- `scan`: discover `_axis-video._tcp` through the DNS-SD API and print the model, MAC, hostname and IPv4 addresses.
- `get`: print the current IPv4 settings using `getNetworkInfo` from the Network Settings API.
- `set`: assign a static address or switch to DHCP with `setIPv4AddressConfiguration`. It verifies the credentials and current settings before writing and asks for confirmation.
- HTTP Digest authentication (MD5 and SHA-256) with fallback from HTTP to HTTPS.
