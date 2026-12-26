# Qair for HarmonyOS NEXT (`com.cex.qair`)

Native global flight tracker & business travel itinerary manager for HarmonyOS NEXT / HarmonyOS 6 & 7 (Phone / Foldable / Tablet / 2-in-1).

This repository hosts official unsigned `.hap` release packages and SHA-256 checksums for **Qair**.

## Highlights

- **HarmonyOS Native Liquid Glass (`ImmersiveMaterial`)**: Enabled by default across the floating bottom tab bar, dual floating tablet/PC sidebar pills, and frosted segmented controls with per-component local fallback.
- **Adaptive Phone / Tablet / 2-in-1 Workspace**:
  - 3-column Trips / Flights / Passport workspace with live Flight Detail & interactive 3D Globe / 2D World Map and draggable split divider.
  - 3-column Tablet/PC Settings layout (Left Floating Sidebar Rail + Settings Master List with active highlight + Draggable Split Divider + Right Detail Stack).
  - Appearance setting for toggling Tab Labels (`Show Tab Labels`), defaulting to icon-only on Tablet/PC sidebars and labeled on Phones.
- **Pure Rust NAPI Core (`libqair_core.so`) & Offline Airport DB**: Great-circle geodesics, offline flight extrapolation, Flight Passport analytics, `.pkpass` / IATA BCBP parsing, and compressed OurAirports SQLite (`< 1 ms` indexed lookup).
- **16-Locale Support + RTL**: Full alignment across 16 languages including `ar-SA` RTL layout, plus QID / qCloud and `@qmart/bug-sdk v1.1.0`.

## Installation

Download the latest unsigned `.hap` from [Releases](https://github.com/llnode/qair-hap/releases), verify the `.sha256` checksum, and sign/install on your HarmonyOS device.
