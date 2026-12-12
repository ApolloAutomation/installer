# M-1 firmware options in the installer

The M-1 offers two WLED firmwares in the installer, both served from GitHub Pages:

- WLED 16.0.1 (Rev6 only, default) from ApolloAutomation/WLED-M1:
  - https://apolloautomation.github.io/WLED-M1/manifest.json
- WLED-MM 14.5.1 from ApolloAutomation/WLED-MM-M1. Two hardware revisions:
  - Rev6: https://apolloautomation.github.io/WLED-MM-M1/Rev6_14.5.1/manifest.json
  - Rev4: https://apolloautomation.github.io/WLED-MM-M1/14.5.1/manifest.json

WLED 16.0.1 is the default. It is a single merged full-install image (bootloader, partition
table, otadata, application, and LittleFS factory config) built from ApolloAutomation/WLED-M1.
The full image is what gives a factory-fresh 64x64 boot: it covers flash up to 0xff0000, leaving
only the coredump partition. Its manifest sets new_install_prompt_erase, which makes esp-web-tools
*offer* a full erase as an unticked checkbox rather than always erasing. It is offered for Rev6
only, so Rev4 owners must switch to the WLED-MM 14.5.1 (Rev4) variant; the `variantNotes` under the
toggle say where the revision is printed.

The M-1 entry sets `"platform": "wled"`, so step 3 of the wizard gives the WLED onboarding
(open Apollo M-1 hotspot at 4.3.2.1, discovered WLED integration, WLED web UI for effects and
manual OTA) instead of the ESPHome Device Builder "Take control" flow. Step 3 does not name an OTA
file, because the only `_ota.bin` published (WLED-M1's M-1_ota.bin) is a Rev6 image. The hardware
can run ESPHome, we just do not offer an ESPHome build yet. When we do, add that manifest as another variant and mark it in a
`platforms` map (`"platforms": { "stable": { "<variant>": "esphome" } }`); step 3 then switches
back to the ESPHome instructions whenever that variant is selected, and stays WLED for the rest.

Because the default variant has no classic installer page of its own, the M-1 page now loads with
the "Classic installer" link hidden and the header GitHub link pointing at WLED-M1; both come
back when a 14.5.1 variant is selected (the Apollo Automation Pulse choice keeps it hidden).

Rev6 owners already on WLED-MM 14.5.1 can OTA to 16.0.1 with the M-1_ota.bin app-only image
(same partition table preserves settings). Rev4 owners must not: M-1_ota.bin uses the Rev6
(MOONHUB) pinout. The installer only serves the first-flash full image.

Release notes: WLED-MM-M1's only GitHub release (25.7.14.1) predates both builds its manifests
serve (25.8.19.1 for Rev4, 25.10.9.1 for Rev6), so the installer shows "Installs firmware version
..." for those variants instead of that release's notes. Publishing releases for those versions
brings the notes back with no installer change.

Hosting: WLED-MM-M1 serves the 14.5.1 manifests from committed files via legacy branch Pages.
WLED-M1 serves the 16.0.1 manifest through an Actions Pages workflow
(.github/workflows/apollo-pages.yml) that publishes manifest.json plus M-1_full_install.bin
from the latest GitHub release, so the 16MB image never enters git history.

## Apollo Automation Pulse

The M-1 also offers **Apollo Automation Pulse (formerly Game Day Scoreboard, Rev6 only)**, an ESPHome sports scoreboard and display firmware from
ApolloAutomation/gameday-scoreboard-main. It flashes that repo's `firmware/moonhub75/` release
manifest, the M-1's build of that firmware. This installer is the M-1's only install page for it,
so its `installers` entry is `null` and the "Classic installer" link stays hidden for that choice;
the repo's own install page is for boards people build themselves. One build covers
one panel or two side by side (the panel count is picked on the panel's device page). Its
`platforms` entry is `pulse`, so step 3 walks through Wi-Fi (the installer's prompt or the
"Apollo Pulse xxxxxx" hotspot) and picking a team at `gameday-xxxxxx.local`, with Home Assistant
optional. The variant follows the repo's releases: its manifest only exists once a release is
tagged on that repo's `main`.

## Setup hotspot (verified against the shipped images, not WLED defaults)

Both the 16.0.1 and 14.5.1 Apollo builds broadcast an **open** hotspot named `Apollo M-1`, not
the stock WLED `WLED-AP` / `wled1234` pair. The string `wled1234` is absent from `M-1_full_install.bin` and from
`Apollo_M-1_Rev6_14.5.1.bin`, while the sibling default `wledota` is present in both, so `apPass`
is empty. The m1-b8 release notes state it directly: "STEP 1: join the open Apollo M-1 WiFi", and
list "cleaner hotspot name: the setup WiFi is now just Apollo M-1 (no serial-number suffix)" as new
in that build. That compares b8 with the earlier 16.0.1 bundles (b1-b7); the WLED-MM 14.5.1 build
never added a suffix (its env sets `WLED_AP_SSID` without `WLED_AP_SSID_UNIQUE`), so step 3 names
plain `Apollo M-1`. Setup address is 4.3.2.1.
