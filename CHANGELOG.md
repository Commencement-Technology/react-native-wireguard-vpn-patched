# Changelog

All notable changes to this fork are documented here.

## [1.0.22-patch.2] — 2026-04-12

### Added
- `excludedApps?: string[]` field to `WireGuardConfig` TypeScript interface.
- Improved JSDoc on all exported types and methods.
- `tsconfig.json` for consistent library builds.
- This changelog.

### Fixed
- Package name in linking error message corrected to `react-native-wireguard-vpn-patched`.

---

## [1.0.22-patch.1] — 2026-04-10

### Added (Android — `WireGuardVpnModule.kt`)

**VPN Permission Request (`VPN_PERMISSION_REQUIRED`)**

`connect()` now calls `VpnService.prepare()` before starting the tunnel.
If Android requires the user to grant permission, the module:
- Presents the system VPN permission dialog via `startActivityForResult(intent, 1000)`.
- Rejects the connect promise with error code `VPN_PERMISSION_REQUIRED`.
- Returns without starting the tunnel.

Without this fix, calling `WireGuard.connect()` on a device that had never granted VPN
permission produced a silent failure or a native crash with no actionable error code.

**Split Tunneling (`excludedApps`)**

`connect()` now accepts an `excludedApps` array. Each entry is an Android package name.
The module calls `VpnService.Builder.excludeApplication()` for each package, routing
those apps through the device's regular internet connection instead of the VPN tunnel.
Per-app failures are logged and non-fatal — the tunnel still comes up even if one
package name is invalid.

---

## [1.0.22] — upstream baseline

Original `react-native-wireguard-vpn` release by usama7365.
See: https://github.com/usama7365/react-native-wireguard-vpn
