# Vessel traffic in Flensburg with ArcGIS GeoAnalytics Engine

[Open the PySpark notebook](geoanalyticsEngine.ipynb)

Where do ships report their positions most often? Which vessels remain near the same location for at least 12 hours? This example uses one month of Automatic Identification System (AIS) data to explore those questions around the port of Flensburg, Germany.

## Results from the original run

| Stage | Result | Interpretation |
| --- | ---: | --- |
| Read Parquet from S3 | 317,981,590 | Individual position reports |
| Aggregate into 1 km hexagons | 726,234 | Bins with report counts |
| Filter to the port area | 109,980 | Reports inside the bounding box |
| Find prolonged stops | 58 | Dwell centers using a 10 m distance and 12 h duration threshold |
| Reconstruct regional routes | 689 | Tracks split at 24-hour boundaries for call signs seen in the port |
| Trace one vessel | 30 | Daily tracks from 70,702 positions across the month |

The hexagons count transmissions. Frequent reporting or a long stay can make a location appear busy even if few vessels visit. The route analysis includes **all call signs seen in the port**, including vessels that never met the dwell threshold.

## Run the notebook

1. Use a PySpark notebook environment with an active `spark` session, licensed ArcGIS GeoAnalytics Engine configured for the cluster, Matplotlib, and IPython. The original kernel used `%%display`, `%%HTML`, and `%matplot`. If unavailable, use DataFrame previews such as `df.show(5)`, follow the map links, and use your environment’s plotting support.
2. Supply your own AIS Parquet files. The original dataset and cluster configuration are external to this repository. For S3, configure read access through the cluster’s storage connector and execution role.
3. Set the following variables on the **Spark driver** before starting the session. Use your platform’s secret manager for credentials. Keep values out of notebook cells, logs, and version control.
4. Run the cells in order. Start with a small sample to check geometry and timestamp parsing before counting the full dataset. Change the Flensburg bounds, regional extent, plot limits, and example call sign if your data cover a different area.

| Variable | Purpose |
| --- | --- |
| `ARCGIS_USERNAME` | Account authorized for GeoAnalytics Engine |
| `ARCGIS_PASSWORD` | Password supplied at runtime |
| `AIS_PARQUET_PATH` | Spark-readable path or pattern such as `s3://example-bucket/ais/month/*.parquet` |

### Required input columns

| Column | Expected value |
| --- | --- |
| `Longitude`, `Latitude` | Numeric coordinates in WGS 84 decimal degrees |
| `#Timestamp` | Text formatted as `dd/MM/yyyy HH:mm:ss` in a consistent time zone |
| `Callsign` | Vessel identifier used for grouping |
| `Name` | Vessel name displayed in the port sample |

Check for missing or reused call signs before interpreting tracks. The code assumes Spark resolves column names without regard to case. If case sensitivity is enabled, use `Callsign` consistently in the single-vessel section.

## Maps and reproducibility

The notebook links to four existing ArcGIS web maps. They may require separate access and do not reflect your own run. The final plot reads European boundaries from an external feature service. You can skip the map embeds and the boundary overlay when working offline with local data.

The original run used about 10 GB of Parquet data. Full counts trigger Spark jobs, and collecting port call signs brings them into driver memory. For larger regions, consider a distributed join on distinct call signs.

Saved outputs and session metadata have been cleared for privacy. Run the cells to generate your own plots and tables. Review any outputs for identifiers before sharing a copy.
