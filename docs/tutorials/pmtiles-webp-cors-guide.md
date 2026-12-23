# PMTiles WEBP with Native Transparency (MEGA S4 + Cloudflare R2)

This guide covers the workflow for publishing raster PMTiles with WEBP tiles and native Alpha transparency, using a Data Lake (S3-compatible, e.g. MEGA S4) and a distribution layer (Cloudflare R2) with CORS.

## 1. Generate a COG with Alpha (Lossless)

Use GDAL to convert an RGB orthomosaic with an Alpha band (e.g. DJI M3M Band 5) to a COG with DEFLATE compression:

    gdal_translate -of COG input_master.tif output_cog_deflate_alpha.tif \
      -ot Byte -b 1 -b 2 -b 3 -b 5 \
      -colorinterp_1 red -colorinterp_2 green -colorinterp_3 blue -colorinterp_4 alpha \
      -co COMPRESS=DEFLATE -co PREDICTOR=2

**Note**: If your Alpha band is Band 4 instead of Band 5, adjust the `-b` flags accordingly. Use `gdalinfo` to inspect the band layout of your input file.

## 2. Generate PMTiles WEBP with `--rgba`

Use `rio-pmtiles` to convert the COG into PMTiles with WEBP tiles and native transparency:

    rio pmtiles output_cog_deflate_alpha.tif output_webp.pmtiles \
      --format WEBP --rgba --co QUALITY=85

The `--rgba` flag copies the Alpha band into the WEBP tiles. Without it, the background will render black in the viewer.

## 3. Configure CORS on Cloudflare R2

In the R2 bucket settings, set the CORS policy to allow the GeoLibre web viewer origin (and any other origin you use for embedding):

    [
      {
        "AllowedOrigins": [
          "https://web.geolibre.app",
          "https://share.geolibre.app"
        ],
        "AllowedMethods": ["GET", "HEAD"],
        "AllowedHeaders": ["*"],
        "ExposeHeaders": [
          "Content-Length",
          "Content-Range",
          "ETag",
          "Last-Modified",
          "Accept-Ranges"
        ],
        "MaxAgeSeconds": 3000
      }
    ]

**Note**: If you embed the viewer in a third-party site (e.g. Wix), add that origin or use `"*"` for public data.

## 4. Add to GeoLibre

In GeoLibre Desktop, add the PMTiles layer using the **public URL** of the file in R2:

    https://pub-xxxxx.r2.dev/path/to/output_webp.pmtiles

Save the project and generate a shared link. The Alpha transparency will render natively in the web viewer without manual NoData configuration.

## Troubleshooting

- **Black background**: The `--rgba` flag was omitted, or the input COG does not have an Alpha band. Check with `gdalinfo` and regenerate the COG with the correct `-b` flags and `-colorinterp_4 alpha`.
- **CORS error in the browser**: Verify that the R2 CORS policy includes the viewer origin and exposes `Content-Range` and `Accept-Ranges`.
- **404 Not Found**: Ensure the file name and folder path in the URL match exactly (case-sensitive).
