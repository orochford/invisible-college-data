# Invisible College: starter collection

A ready-made library for Invisible College, a research workbench for UAP, esoteric and cryptozoology research.
The app's setup wizard downloads it from this repository's releases and installs it into the UAP research area.

## What it contains

Only official records that may be freely redistributed:

| Collection | Documents | Source | Licence |
|---|---|---|---|
| PURSUE releases | 520 | US Department of War / AARO, https://www.war.gov/ufo/ | Public domain in the US (17 U.S.C. § 105) |
| AARO imagery | 49 | All-domain Anomaly Resolution Office, https://www.aaro.mil/UAP-Cases/Official-UAP-Imagery/ | Public domain in the US (17 U.S.C. § 105) |
| Project Blue Book index | 25 | US Air Force case files via the National Archives / Internet Archive, https://archive.org/details/bluebook | Public domain |

The pack holds the documents' extracted page text, search chunks and embeddings (BAAI/bge-m3), and data derived
from these documents only: sightings, sky checks, events, the entity graph and its quotes, flaps, resemblance
scores and graph communities. Original PDF and image files are not included; each document keeps its source URL.

Every quote in the derived data was checked to come from an included document. Some agency releases contain
third-party material (for example press clippings); those parts keep their original rights.

## Files

Each release has the pack (`.zip`), its manifest (`.manifest.json`, with licences, attribution, table sizes and
checks) and, once the app's signed index is in place, `starter.json` for the setup wizard.

Not affiliated with any government agency.
