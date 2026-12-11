# Bangkok Building Footprints · GIS Workshop

An archive of a 2017 QGIS workshop exercise. The assignment was to digitize five Bangkok building footprints from aerial imagery, compare them with OpenStreetMap data, and present the differences.

## What's here

| File or folder | Contents |
| --- | --- |
| [Workshop instructions (PDF)](docs/gis-workshop-instructions.pdf) | The original assignment, in Thai. |
| [Workshop presentation (PPTX)](docs/bangkok-building-footprints.pptx) | The original presentation. |
| [`QGIS/project.qgs`](QGIS/project.qgs) | The workshop project alongside its source layers. |
| [`QGIS/`](QGIS/) | Shapefile sets, a Bangkok OSM extract, comparison images, and other project and backup files. |

## Opening the project

1. Clone or download the entire repository. Open `QGIS/project.qgs` in QGIS rather than the similarly named file at the repository root: the shapefile companion files are in `QGIS/`.
2. Keep each shapefile's companion files next to it and keep the project and source data in their existing directories.
3. The project was saved with QGIS 2.18.7. Its Google Satellite layer uses the old OpenLayers plugin, and the **Intersection** and **Symmetrical difference** layers point to processing outputs outside this repository. Those layers may not load. The original project has not been migrated or tested in a current QGIS release; save any migration as a separate copy.

The map data and project files are preserved as uploaded. The documentation files were moved without editing their contents.
