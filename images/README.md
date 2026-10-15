# Firmware UI capture sources

These five PNG files are actual 320 × 240 production LVGL native renders, captured
on 2026-10-15 from UI source `84a3ecf6`. They use the Wio L2 native module in
artifact `11961803314` from successful Pages/native run `38714841112`.

- `firmware-tracker-card-native.png`: full-width Routes card and bottom Menu.
- `firmware-tracker-actions-native.png`: content-sized flat Route Actions dialog.
- `firmware-map-menu-native.png`: stable Map menu entries and outlined taskbar.
- `firmware-map-navigation-native.png`: Navigation management dialog.
- `firmware-map-help-native.png`: fixed Help header and compact touch close.

These previews use sample KML, map data and simulated GPS. The Tracker fix matches
the sample route start, producing zero distance. No administrative search dataset
is loaded in that preview, so its region is explicitly unknown. Nav is hidden in
previews without a supported calculation runtime.

Native renders show implemented layout and interactions; they are not camera
captures, physical touch acceptance or on-device navigation evidence. All three
native targets and the Map/Tracker page, pointer/layout and X/x dismissal tests
passed in the cited run. These captures do not announce a stable firmware release.
