# Screenshot provenance

These PNG files are unedited window captures of Trail Mate Center running on Windows in English. They illustrate `6.1 Creating a Map Pack with Center.md`.

- Center: 0.0.4-alpha release preparation build, commit `b144211` on `codex/poi-free-map-packs`.
- Area: City of London, Greater London, England, United Kingdom; administrative level 6.
- Bounds: west -0.1138295, south 51.5068709, east -0.0727619, north 51.5233122.
- Input: Geofabrik `greater-london-latest.osm.pbf`, downloaded using Center's **Download Selected PBF** action.
- Base: OSM, zoom 1–18.
- Mode: text-free basemap with dynamic map annotations; Urban preset.
- Group ranges: places 1–18, roads 7–18, facilities 10–18.
- Preview: selection centre at z18; five road names, two places, one facility name.
- Export: completed through the application; 924 PNG tiles, 883 JSONL index files, 37,458 annotation rows, 1,816 searchable places and 1,961 search names.
- Validation: every JSONL record parsed; per-zoom row totals matched the manifest; every raster PNG had 256×256 dimensions. Metadata confirmed all 18 export zooms were text-free. The generated font and search resources were present.
- Source SHA-256: `B6828B5D3A60BE44D37E01869A66A73268DEA4D6CDA463E312FECFB16DE5EE55`.
- Data diagnostics: 16 annotation index tiles were clipped at the export limit; five invalid source relations outside the requested area were recorded in the generated geometry warnings.

The download and source paths visible in these screenshots belong to the example workstation. Readers should select their own paths. The images show desktop preparation, not device-side screenshots or a hardware certification.

The PBF and exported map data are not stored in this wiki repository. Preserve OpenStreetMap attribution and the generated font licence when redistributing exported resources.
