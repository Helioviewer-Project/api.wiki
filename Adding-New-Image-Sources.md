# 0. Learn about the Pipeline
In this section, I discuss how images go from an observatory to being available on Helioviewer.
From this information, I hope that the following steps for adding new data will make sense, and will give you some context about the updates that need to be made.

## Source Data
During an observatory's regular operation, the measurements made are typically processed into a Flexible Image Transport System (FITS) file. Science data is typically processed to different levels. FITS files that contain data at lower processing levels are typically not ideal for visualization purposes. FITS files at higher data processing levels are more commonly used for analysis and visualization. These data are preferred as the source files that are used to make a JPEG2000 file for use with the Helioviewer Project.

Mission/instrument teams typically produce images of their data in JPEG or PNG format for visualization. There is usually a process that takes the higher-level FITS file and applies some image scaling and a colormap (color table) to produce an image. We recommend using the same image scaling process for producing a JPEG2000 image.

Finally, we require that the JPEG2000 images produced are rotated so that "north is up", meaning that the north-south rotation axis of the Sun is parallel with the vertical axis of the array the data is held in. We are working to remove this requirement but it does have implications for the metadata stored in the JPEG2000 file.

## JPEG 2000 Compression
Helioviewer makes use of the JPEG2000 (`*.jp2`) file format.
This type of image format boasts excellent compression ratios,
allows embedding arbitrary metadata in the files,
allows reading partial regions of an image,
and allows multiple images to be merged into a single file.

In order for data to be used in Helioviewer, the FITS images have to be converted into grayscale JPEG2000 files, with the FITS header containing World Coordinate System (WCS) information embedded as XML within the JPEG2000 file. Example JPEG2000 headers are shown below. Helioviewer Project clients - helioviewer.org, JHelioviewer and SunPy - use the FITS header information to correctly overlay images in the client.

Helioviewer clients read the `<fits>...</fits>` part of the JPEG2000 metadata to calculate where the image should be rendered in the client. If the source data is not provided so that "north is up", then the WCS in the `<fits>...</fits>` part of the JPEG2000 metadata needs to be changed to fulfill the "north is up" requirement. Although not required, we recommend storing the original rotation information in the `<helioviewer>...</helioviewer>` part of the metadata.

## Helioviewer Preprocessing
Creation of FITS and JPEG2000 files are considered upstream processes.
The Helioviewer Project doesn't manage creation of JPEG2000 files, we retrieve them from data providers.

When Helioviewer gets a new source of JPEG2000 files, a patch has to be applied to Helioviewer's source code to be able to serve
the images. The patch has to do the following:

- Define where to get the jp2 image files (a *server definition*, section 4).
- Add new database identifiers for the new data source (sections 2 and 3).
- Define a selection hierarchy for the Helioviewer UI (i.e. user will select SOHO > LASCO > C2, or SDO > AIA > 304).
- Define how to read the jp2 files if non-standard fields are used (section 1.b).
- Define image processing steps such as adding color or making portions of the image transparent. **This is done in two places**: the image class used by screenshots (section 5) and the layer recipe used by the movie engine (section 5.c). A source that is missing from either one renders in the browser but fails in that product.
- Define watermark information, the text that appears for the data source in Helioviewer movies & screenshots (the default is the label hierarchy, see 5.a).
- Add attribution to the helioviewer.org About Dialog (`<web>/dialogs/about.php`).

After these updates are made, Helioviewer will be able to read a list of JPEG2000 files, add them to its internal database of images,
and enable loading the images on Helioviewer.org and JHelioviewer.

### Where things live (quick map)

| What | Where |
|------|-------|
| Datasource ids and labels | `<api>/install/helioviewer/db.py` (`create_datasource_table`, `create_datasource_property_table`) and a dated `.sql` file in `<api>/install/database/` |
| JP2 metadata parsing, custom label keys | `<api>/install/helioviewer/jp2parser.py` (`JP2parser.getData`, `get_detection_keys`, `get_storage_suffix`) |
| Ingestion into the `images` table | `<api>/install/helioviewer/jp2.py` (`insert_images`) |
| Download server definitions | `<api>/install/helioviewer/hvpull/servers/*.py`, registered in `<api>/install/helioviewer/hvpull/net/daemon.py` (`ImageRetrievalDaemon.get_servers`) |
| Downloader entry point | `<api>/install/downloader.py` (`-d <server>`) |
| Image class (screenshots, browser tiles, legacy movies) | `<api>/src/Image/ImageType/<INSTRUMENT>Image.php`, chosen by `<api>/src/Image/Factory.php` |
| Movie layer recipe (fast movie engine) | `<api>/src/Movie/FastMovie.php`, `layerRecipe()` |
| Color tables | `<api>/docroot/resources/images/color-tables/*.png`, generator `<api>/scripts/gen_color_tables/gen_color_table.php` |
| Occulter / alpha masks (coronagraphs) | `<api>/docroot/resources/images/alpha-masks/*.png` |
| About dialog attribution | `<web>/dialogs/about.php` |

# 1. Gather Information
In general, you will need to know the following things about your new datasource:

* Where to get jp2 images. This can be a remote web directory with jp2 files, or a local folder with jp2 files.
* All the different instruments and measurements that are provided by your new datasource, and an idea of the selection hierarchy.
* Machine readable information available from your jp2 files. This comes from FITS metadata embedded as XML in the jp2 file.

## 1.a. Getting machine readable information
This is the name that the data ingestion scripts will see when importing the jp2 image. To get the exact name, download a jp2 for each new measurement and run `get_jp2_info.py` on it. The script adds `../../install/helioviewer` to its import path, so run it **from its own directory**, with the Python virtual environment that the installer creates in `<api>/install/venv`:

```
cd <api>/management/data
../../install/venv/bin/python get_jp2_info.py <jp2 file>
```

NOTE: This script connects to the Helioviewer database (it reads `<api>/install/settings/settings.cfg`, or the file given with `-c`), so it must run where the database is reachable. In the docker compose environment that is the `api` container, where the API is checked out at `/var/www/api.helioviewer.org` and the venv is at `/var/www/api.helioviewer.org/install/venv`.

This will print the information found in the FITS header which is needed for data ingestion, and says `<value> not found in database` for every level that does not exist yet. For example, for EUI HRI 1216, it prints the following

```
observatory: Solar_Orbiter
instrument: EUI
detector: HRI_LYA
measurement: 1216
```

These are the values that must be set as `fitsName` in the `datasource_property` table for data ingestion to work.

Caveat: `get_jp2_info.py` has its own small copy of the custom-key table (`OBSERVATORY_KEYWORDS`, RHESSI and Hinode only). The ingestion itself uses `JP2parser.get_detection_keys()` in `jp2parser.py`, which also knows PUNCH and SPICE. If you add custom keys (1.b), the ingestion list is the one that matters; update the script's copy too if you want it to print your keys.

## 1.b Custom Labels

The default `observatory`, `instrument`, `detector`, `measurement` covers the hierarchy for many data sources,
but it doesn't cover all of them. For example, RHESSI uses `observatory`, `energy band`, `reconstruction method`; Hinode XRT uses two filters; PUNCH uses the product title; SPICE uses a spectral line.

The list of keys that identify a source is in one place now: `jp2parser.py:JP2parser.get_detection_keys(img)`. Both `jp2.py:insert_images` and the rest of the pipeline call it. The current table is:

```python
if img['observatory'] == "Hinode":
    leafs = ["observatory", "instrument", "detector", "filter1", "filter2"]
elif img["observatory"] == "RHESSI":
    leafs = ["observatory", "energy_band", "reconstruction_method"]
elif img["observatory"] == "PUNCH":
    leafs = ["observatory", "instrument", "title"]
elif img["instrument"] == "SPICE":
    leafs = ["observatory", "instrument", "measurement", "line"]
else:
    leafs = ["observatory", "instrument", "detector", "measurement"]
```

To add custom labels for a new source:

1. In `JP2parser.getData()`, read your extra values from the JP2 metadata into the image dictionary. RHESSI does this in `_process_rhessi_extras`, SPICE in `_get_spice_line`; the same method is also where per-source fixes of the standard fields live (CCOR-2's measurement is forced to `white-light` there, for example).
2. Add a branch to `get_detection_keys()` returning your key list, in the order of the UI hierarchy.
3. If the files should be stored under a directory other than the default `nickname/YYYY/MM/DD/measurement`, add a branch to `get_storage_suffix()` as Hinode, RHESSI and PUNCH do.

The `datasource_property` rows (section 3) then use your key names' values as `fitsName`.

# 2. Create Datasource IDs
The first step is to create new ids for each measurement. Update `<api>/install/helioviewer/db.py:create_datasource_table` with the new data source, so that fresh installs get it.

If you already have a database instance running, then also insert that new data source into the existing `datasources` table. Create a sql file with the insert statements in `<api>/install/database/`, named `YYYY_MM_DD_<source>.sql`, to help mirrors easily update their database. Recent examples to copy from: `2026_09_10_solohi_source.sql` (one source), `2026_07_23_spice_source.sql` (eight sources), `2025_05_30_ccor.sql` (two sources plus a label rename).

The table's columns are:

```sql
INSERT INTO datasources (id, name, description, units, layeringOrder, enabled, sourceIdGroup, displayOrder)
VALUES (503, 'SoloHI', 'Solar Orbiter Heliospheric Imager', NULL, 1, 0, '', 0);
```

(`groupOne`, `groupTwo`, `groupThree` also exist and default to 0.)

Pick an `id` that does not collide with anything in `db.py` or in the existing sql files; sources added recently used blocks well above the historical ids (SoloHI 503, SPICE 601-608). Keep the same id on every mirror.

TODO: Still need to understand `layeringOrder`, `sourceIdGroup`, and `displayOrder`. For now just set:
- `layeringOrder` to 1 (disk images). The table uses 2 for LASCO C2 and 3 for LASCO C3, so a coronagraph with a larger field of view gets a larger number and is layered above the disk.
- `sourceIdGroup` to `''`
- `displayOrder` to 0
- `enabled` to 0. The ingestion flips `enabled` to 1 the first time it stores an image for the source (`db.py:enable_datasource`), and the UI lists only enabled sources.

# 3. Create datasource properties
Each new data source created in step 2 needs fields added to the `datasource_property` table. This is the text that will show up in the UI. Typically this will use uiOrder 1, 2, 3, 4 in the form Observatory, Instrument, Detector, Measurement. All of this information can be gathered with the information in section 1.a. If you're using custom fields, the `name` field can be used to set the label, and the
`fitsName` field should match the value read from a jp2 file for your custom label.

Add these property insertions to the sql file created in section 2.

```sql
INSERT INTO datasource_property (sourceId, label, name, fitsName, description, uiOrder)
VALUES
    (503, 'Observatory', 'SOLO',   'Solar_Orbiter', 'Solar Orbiter', 1),
    (503, 'Instrument',  'SoloHI', 'SoloHI',        'SoloHI',        2),
    (503, 'Measurement', 'Difference Mosaic', '5400', 'Difference Mosaic', 3);
```

- `label` is the level: Observatory, Instrument, Detector, Measurement (or your custom label names).
- `name` is the display name that will be shown in the web application. It is also what the API code sees (see 5.a: the image class and the movie recipe are chosen from these names, not from `fitsName`).
- `fitsName` is the value in the image metadata used for data ingestion.
- `description` should be the expanded name of the acronym.
- `uiOrder` is the order the dropdowns should appear. **It must be unique within a source**: CCOR-2 shipped with two rows at uiOrder 2 and needed a fix (`2026_09_24_ccor2_fix.sql`).

# 4. Add a Server Description
The server description points Helioviewer to the URL used for downloading images for the new datasource. It lives in `<api>/install/helioviewer/hvpull/servers/`. Each file defines a class extending `DataServer` (or `DataServerPauseDelayDefinesDefaultStartTime`) from `servers/__init__.py`, with `compute_directories()` returning the directories to browse for a date range. Refer to other server definitions in that folder for implementation details; `solohi.py` and `spice.py` are small recent ones.

After defining the server definition, register it in `<api>/install/helioviewer/hvpull/net/daemon.py`, in `ImageRetrievalDaemon.get_servers()`. This returns a dictionary in the form `{filename: ClassName}`; add your filename, classname pair to it. (It used to be in `daemon.py` at the hvpull root; the file moved to `hvpull/net/`.)

The `filename` mentioned above is the name that will be used for the `-d` parameter of `downloader.py`:

```
cd <api>/install
venv/bin/python downloader.py -d <filename> -s <start> -e <end>
```

There is a test for the registration pattern in `<api>/install/__test__/test_spice.py` that you can copy for your server.

# 5. Add Image to API
The API backend needs to know how to handle the new image type. This has to be done in **two** places, because the screenshot renderer and the movie engine are separate code:

- 5.a / 5.b: an image class in `<api>/src/Image/ImageType/`, used by screenshots, the browser's tiles and the legacy movie path.
- 5.c: a case in `FastMovie::layerRecipe()`, used by every movie made since the fast movie engine was deployed (November 2026).

## 5.a Image class (screenshots and tiles)

Create a new class in `<api>/src/Image/ImageType`. The class name must be `Image_ImageType_xxxImage` and the file `xxxImage.php`. Use `EUIImage.php` as your starting point as it is the simplest form of image source (there is no `EUIVImage.php`).

`xxx` is not free to choose: `<api>/src/Image/Factory.php:getImageClass()` derives it from the `name` values of the source's `datasource_property` rows (the `$uiLabels` array below). The rule is:

| labels | class |
|--------|-------|
| `[*, SECCHI, CORn, ...]` | `CORImage` |
| `[*, SECCHI, X, ...]` | `strtoupper(X)Image` (EUVI) |
| `[TRACE, ...]` | `TRACEImage` |
| `[Hinode, ...]` | `XRTImage` |
| `[RHESSI, ...]` | `RHESSIImage` |
| `[PUNCH, ...]` | `PUNCHImage` |
| anything else | `strtoupper(instrument label)Image`, e.g. `[SDO, AIA, ...]` â†’ `AIAImage` |

So for a standard hierarchy, name the file after the upper-cased Instrument `name` (`SoloHI` â†’ `SOLOHIImage.php`). If your observatory label needs its own rule (one instrument name shared by several observatories, or a name with characters that cannot be in a file name such as `CCOR-1`), add a branch to `getImageClass()`.

In the constructor you must set a color table (see 5.b). In this context, `$uiLabels` is an array of Observatory, Instrument, Detector, Measurement in the form:

```
{
    {
        'label': 'Observatory',
        'name': Your Observatory name
    },
    {
        'label': 'Instrument',
        'name': Your Instrument Name
    },
    {
        'label': 'Detector',
        'name': Your Detector Name
    },
    {
        'label': 'Measurement',
        'name': Your measurement
    }
}
```

These were defined in section 3.

`getWaterMarkName()` no longer has to be defined: the base class `Image_HelioviewerImage` returns the label names joined with spaces (`SDO AIA 304`). Override it only if the watermark should say something else.

A coronagraph also needs an occulter mask: a PNG in `<api>/docroot/resources/images/alpha-masks/` and the mask options in the constructor; see `LASCOImage.php`, `CORImage.php`, `COSMOImage.php` or `PUNCHImage.php`.

## 5.b Color tables

You will also need to create color tables for the image. For this you will need to work with Jack and/or Bogden to gather information about the desired colors. There may be some manual effort here. For EUI I was given a text file describing the RGB colors that I needed to convert into the png usable for helioviewer. If you have a text file with the RGB values available, you may use `<api>/scripts/gen_color_tables/gen_color_table.php` to create the png (the expected input is one `r g b` triple per line, 256 lines).

Put the png in `<api>/docroot/resources/images/color-tables/`. The existing files follow `<OBSERVATORY>_<INSTRUMENT>_<measurement>.png` (`SDO_AIA_304.png`, `STEREO_EUVI_171.png`) or `<INSTRUMENT>_<measurement>.png` (`EUI_174.png`, `SUVI_94.png`); a grayscale source (HMI, MDI, GONG) uses no table at all.

Then program your `xxxImage.php` class to return the appropriate color table (`$this->setColorTable($path)` before calling the parent constructor), and reference the same file in the movie recipe (5.c).

## 5.c Movie layer recipe (fast movie engine) â€” required since November 2026

Movies are no longer rendered through the image classes. The movie engine, `<api>/src/Movie/FastMovie.php`, decodes and colours each layer itself, and it has its own table of what makes each instrument look right: `layerRecipe(array $uiLabels, string $date)`. **A source that is not in this table cannot be put in a movie.** The engine throws `No image type for layer <Obs>/<Instr>/<...>` for the layer, each frame fails, and after 4 failed frames the movie is aborted with

```
Error encountered during movie frame compilation: ... No image type for layer SOLO/SoloHI/Difference Mosaic
```

in the worker log and in the movie's error status. The browser still shows the images (tiles do not go through this table), which is why a missing recipe is easy to overlook.

`layerRecipe()` picks an instrument key from the label names with the same rules as `Image_Factory::getImageClass()` (5.a), then switches on it. Add a `case` for your key that fills in whichever of these apply:

```php
case 'SOLOHI':
    $recipe['colorTable'] = $tables . 'SoloHI.png';         // the png from 5.b, or leave false for grayscale
    break;
```

The recipe array has these fields:

| field | meaning | example |
|-------|---------|---------|
| `colorTable` | path of the color table png, or `false` for grayscale | `$tables . 'SDO_AIA_' . $wavelength . '.png'` |
| `brightness` | brightness correction factor, or `null` | AIA 304 via `Helper_ImageBrightness` |
| `mask` | occulter mask: `file`, `width`, `height`, `useOffset`, `blackExtent`, optionally `centerTransparent` | see the `LASCO`, `COR`, `COSMO`, `PUNCH` cases |
| `palettedJP2` | `true` when the JP2 carries its own palette and must not be coloured | SWAP before 2013-06-27 |
| `verifyGrayscale` | check the decoded image is grayscale before colouring | SWAP on 2013-06-27 |

Keep the recipe and the image class consistent: same color table file, same mask file and geometry. The two code paths are compared frame by frame when the engine changes, so a source that differs between them shows up as a screenshot that does not match its movie.

Notes:

- If you had to add a branch to `Image_Factory::getImageClass()` in 5.a, add the same branch to the key selection at the top of `layerRecipe()`.
- Movie workers are long-running PHP processes (php-resque) and the worker parent loads `FastMovie.php` once at start. **Restart the movie workers after editing `FastMovie.php`**, otherwise they keep running the old table. In docker compose: `docker compose restart movies`; on a host that runs `scripts/movie_queue.tcsh` from cron, stop the workers and let cron, or a hand run of the script, start them again.
- The unit tests in `<api>/tests/unit_tests/movies/` do not enumerate instruments; there is nothing to register there. `FastMovieColorTableTest` runs over every png in the color-tables directory, so a new table is covered automatically and must be a valid 256-entry table.

# 6. Test
Test `downloader.py` and make sure that the downloader is able to parse files from the new server, then check that the images appear in the `images` table and in Helioviewer's data selector.

Then test every product, because they are separate code paths:

1. **Tiles / browser**: open the source in the web client.
2. **Screenshot**: `?action=takeScreenshot&date=...&imageScale=...&layers=[<Obs>,<Instr>,<Det>,<Meas>,1,100]&x1=...&y1=...&x2=...&y2=...&display=true` (or the screenshot button). This exercises the image class from 5.a.
3. **Movie**: make a short movie of the source (the movie button, or `?action=queueMovie&...` followed by `?action=getMovieStatus&id=<id>&format=mp4&verbose=true` until `status` is 2). This exercises the recipe from 5.c. A missing recipe shows as `status: 3` with the `No image type for layer` error, and the same line in the movie worker log.
4. If the source is a coronagraph, check the occulter is transparent in both the screenshot and the movie, and that a disk layer underneath shows through.

# Appendix A - Troubleshooting
This section details problems that have been observed when trying to add new image sources.

## Bad Date Format
Seen when attempting to add Solar Orbiter data to Helioviewer.
```
ValueError: time data 'solo_L3_eui-fsi174-i' does not match format '%Y_%m_%d__%H_%M_%S'
```

The downloader takes the file's time from its name. The default parser, `get_datetime_from_file()` in `hvpull/servers/__init__.py`, now searches the file name for any of `YYYY_MM_DD__HH_MM_SS`, `YYYYMMDDTHHMMSS` or `YYYYMMDDHHMMSS`, so most names work without changes. If your names use another layout, override the `get_datetime_from_file(self, filename)` method in your server definition; `iris.py`, `solohi.py`, `punch.py` and `solar_orbiter.py` do this. The current error text is `No valid datetime format found in filename: ...`.

## Missing Database Values
If you get a `KeyError` in `jp2.py:insert_images` it is most likely because some field is missing from the database.

The error looks like this:
```
    source = source[str(img[leaf])]
KeyError: '304'
```

If you see this, check the file that it's failing on, and refer to section 1.a for details on what to add to the database. If the key that fails is one of your custom labels, also check `JP2parser.get_detection_keys()` (1.b).

## Movies fail with "No image type for layer"
```
frame 1/30 FAILED (failure 1/3): No image type for layer SOLO/SoloHI/Difference Mosaic
...
Error encountered during movie frame compilation: ... No image type for layer SOLO/SoloHI/Difference Mosaic
```
The source has no case in `FastMovie::layerRecipe()` (section 5.c). Add it and restart the movie workers. If the case is there and the error persists, the workers are still running the old code: restart them.

## Screenshots fail with "Class 'Image_ImageType_xxxImage' not found"
The source has no image class, or the file name does not match what `Image_Factory::getImageClass()` derives from the labels (section 5.a). Check the Instrument `name` in `datasource_property` against the file name.

## Movie and screenshot of the same request look different
The image class (5.a) and the movie recipe (5.c) disagree on the color table, the mask or the brightness correction. Make them reference the same files.

# Appendix B - FITS Fields
For the best compatibility and user experience, the FITS header should be transformed into XML and embedded as an XMLBox in the JPEG2000 header.
It looks like this (as an example):

<details>
  <summary>Sample Header</summary>

```
XML Box (xml ) @ (6500, 6423)
    <meta>
    <fits>
    <SIMPLE>1</SIMPLE>
    <BITPIX>16</BITPIX>
    <NAXIS>2</NAXIS>
    <NAXIS1>4096</NAXIS1>
    <NAXIS2>4096</NAXIS2>
    <EXTEND>1</EXTEND>
    <ORIGIN>SDO</ORIGIN>
    <DATE>2021-06-01T00:09:33.000</DATE>
    <TELESCOP>SDO</TELESCOP>
    <INSTRUME>AIA_4</INSTRUME>
    <DATE-OBS>2021-06-01T00:01:29.132</DATE-OBS>
    <T_OBS>2021-06-01T00:01:30.583</T_OBS>
    <TOBSSTEP>1.00000</TOBSSTEP>
    <TOBSEPOC>1977.01.01_00:00:00.000_TAI</TOBSEPOC>
    <CAMERA>4</CAMERA>
    <IMG_TYPE>LIGHT</IMG_TYPE>
    <EXPTIME>2.9020560</EXPTIME>
    <EXPSDEV>0.00020240554</EXPSDEV>
    <INT_TIME>3.1484375</INT_TIME>
    <WAVELNTH>304</WAVELNTH>
    <WAVEUNIT>angstrom</WAVEUNIT>
    <WAVE_STR>304_THIN</WAVE_STR>
    <FSN>235893077</FSN>
    <FID>0</FID>
    <LVL_NUM>1.50000</LVL_NUM>
    <QUALLEV0>0</QUALLEV0>
    <QUALITY>1073741824</QUALITY>
    <TOTVALS>16777216</TOTVALS>
    <DATAVALS>16777216</DATAVALS>
    <MISSVALS>0</MISSVALS>
    <PERCENTD>100.000</PERCENTD>
    <DATAMIN>-7</DATAMIN>
    <DATAMAX>988</DATAMAX>
    <DATAMEDN>3</DATAMEDN>
    <DATAMEAN>4.7359357</DATAMEAN>
    <DATARMS>6.4962573</DATARMS>
    <DATASKEW>7.4229717</DATASKEW>
    <DATAKURT>284.68384</DATAKURT>
    <OSCNMEAN>0</OSCNMEAN>
    <OSCNRMS>0</OSCNRMS>
    <FLAT_REC>aia.flatfield[:#655]</FLAT_REC>
    <CTYPE1>HPLN-TAN</CTYPE1>
    <CUNIT1>arcsec</CUNIT1>
    <CRVAL1>0.00000</CRVAL1>
    <CDELT1>0.60000002</CDELT1>
    <CRPIX1>2048.50</CRPIX1>
    <CTYPE2>HPLT-TAN</CTYPE2>
    <CUNIT2>arcsec</CUNIT2>
    <CRVAL2>0.00000</CRVAL2>
    <CDELT2>0.60000002</CDELT2>
    <CRPIX2>2048.50</CRPIX2>
    <CROTA2>0.00000</CROTA2>
    <R_SUN>1577.4635</R_SUN>
    <MPO_REC>sdo.master_pointing[:#1458]</MPO_REC>
    <INST_ROT>-0.13163900</INST_ROT>
    <IMSCL_MP>0.60016501</IMSCL_MP>
    <X0_MP>2068.8899</X0_MP>
    <Y0_MP>2009.7500</Y0_MP>
    <RSUN_LF>0</RSUN_LF>
    <X0_LF>0</X0_LF>
    <Y0_LF>0</Y0_LF>
    <ASD_REC>sdo.lev0_asd_0004[:#89405241]</ASD_REC>
    <SAT_Y0>-5.8003411</SAT_Y0>
    <SAT_Z0>9.1231413</SAT_Z0>
    <SAT_ROT>3.1858184e-05</SAT_ROT>
    <ACS_MODE>SCIENCE</ACS_MODE>
    <ACS_ECLP>NO</ACS_ECLP>
    <ACS_SUNP>YES</ACS_SUNP>
    <ACS_SAFE>NO</ACS_SAFE>
    <ACS_CGT>GT3</ACS_CGT>
    <ORB_REC>sdo.fds_orbit_vectors[2021.06.01_00:01:00_UTC]</ORB_REC>
    <DSUN_REF>1.4959787e+11</DSUN_REF>
    <DSUN_OBS>1.5167896e+11</DSUN_OBS>
    <RSUN_REF>6.9600000e+08</RSUN_REF>
    <RSUN_OBS>946.47807</RSUN_OBS>
    <GCIEC_X>0</GCIEC_X>
    <GCIEC_Y>0</GCIEC_Y>
    <GCIEC_Z>0</GCIEC_Z>
    <HCIEC_X>0</HCIEC_X>
    <HCIEC_Y>0</HCIEC_Y>
    <HCIEC_Z>0</HCIEC_Z>
    <OBS_VR>2327.1037</OBS_VR>
    <OBS_VW>28223.582</OBS_VW>
    <OBS_VN>5788.5049</OBS_VN>
    <CRLN_OBS>88.404388</CRLN_OBS>
    <CRLT_OBS>-0.66814470</CRLT_OBS>
    <CAR_ROT>2244</CAR_ROT>
    <ROI_NWIN>268435456</ROI_NWIN>
    <ROI_SUM>0</ROI_SUM>
    <ROI_NAX1>0</ROI_NAX1>
    <ROI_NAY1>0</ROI_NAY1>
    <ROI_LLX1>0</ROI_LLX1>
    <ROI_LLY1>0</ROI_LLY1>
    <ROI_NAX2>0</ROI_NAX2>
    <ROI_NAY2>0</ROI_NAY2>
    <ROI_LLX2>0</ROI_LLX2>
    <ROI_LLY2>0</ROI_LLY2>
    <ISPSNAME>aia.lev0_isp_0011</ISPSNAME>
    <ISPPKTIM>2021-06-01T00:01:27.507</ISPPKTIM>
    <ISPPKTVN>001.197</ISPPKTVN>
    <AIVNMST>453</AIVNMST>
    <AIMGOTS>2001196927</AIMGOTS>
    <ASQHDR>3457118549</ASQHDR>
    <ASQTNUM>3</ASQTNUM>
    <ASQFSN>235893077</ASQFSN>
    <AIAHFSN>235893069</AIAHFSN>
    <AECDELAY>1534</AECDELAY>
    <AIAECTI>0</AIAECTI>
    <AIASEN>0</AIASEN>
    <AIFDBID>241</AIFDBID>
    <AIMGOTSS>13697</AIMGOTSS>
    <AIFCPS>4</AIFCPS>
    <AIFTSWTH>0</AIFTSWTH>
    <AIFRMLID>3337</AIFRMLID>
    <AIFTSID>40960</AIFTSID>
    <AIHISMXB>7</AIHISMXB>
    <AIHIS192>0</AIHIS192>
    <AIHIS348>8252211</AIHIS348>
    <AIHIS604>8388011</AIHIS604>
    <AIHIS860>8388608</AIHIS860>
    <AIFWEN>204</AIFWEN>
    <AIMGSHCE>2900</AIMGSHCE>
    <AECTYPE>0</AECTYPE>
    <AECMODE>ON</AECMODE>
    <AISTATE>CLOSED</AISTATE>
    <AIAECENF>1</AIAECENF>
    <AIFILTYP>0</AIFILTYP>
    <AIMSHOBC>53.891998</AIMSHOBC>
    <AIMSHOBE>67.351997</AIMSHOBE>
    <AIMSHOTC>39.855999</AIMSHOTC>
    <AIMSHOTE>24.927999</AIMSHOTE>
    <AIMSHCBC>2955.7241</AIMSHCBC>
    <AIMSHCBE>2969.4719</AIMSHCBE>
    <AIMSHCTC>2941.7720</AIMSHCTC>
    <AIMSHCTE>2927.2839</AIMSHCTE>
    <AICFGDL1>0</AICFGDL1>
    <AICFGDL2>25</AICFGDL2>
    <AICFGDL3>89</AICFGDL3>
    <AICFGDL4>236</AICFGDL4>
    <AIFOENFL>1</AIFOENFL>
    <AIMGFSN>3</AIMGFSN>
    <AIMGTYP>0</AIMGTYP>
    <AIAWVLEN>8</AIAWVLEN>
    <AIAGP1>0</AIAGP1>
    <AIAGP2>0</AIAGP2>
    <AIAGP3>0</AIAGP3>
    <AIAGP4>0</AIAGP4>
    <AIAGP5>0</AIAGP5>
    <AIAGP6>0</AIAGP6>
    <AIAGP7>0</AIAGP7>
    <AIAGP8>281</AIAGP8>
    <AIAGP9>345</AIAGP9>
    <AIAGP10>748</AIAGP10>
    <AGT1SVY>7</AGT1SVY>
    <AGT1SVZ>-20</AGT1SVZ>
    <AGT2SVY>-4</AGT2SVY>
    <AGT2SVZ>-16</AGT2SVZ>
    <AGT3SVY>-2</AGT3SVY>
    <AGT3SVZ>0</AGT3SVZ>
    <AGT4SVY>57</AGT4SVY>
    <AGT4SVZ>123</AGT4SVZ>
    <AIMGSHEN>12</AIMGSHEN>
    <RECNUM>230361239</RECNUM>
    <DRMS_ID>aia_test.lev1p5:230361239:image_lev1p5</DRMS_ID>
    <PRIMARYK>T_OBS, WAVELNTH</PRIMARYK>
    <HEADSUM>HfdQKZaNHdaNHZaN</HEADSUM>
    <LONGSTRN>OGIP 1.0</LONGSTRN>
    <BLANK>-32768</BLANK>
    <CHECKSUM>ZMjebJhdZJhdbJhd</CHECKSUM>
    <DATASUM>3404142404</DATASUM>
    <DATE_OBS>2021-06-01T00:01:29.132</DATE_OBS>
    <XCEN>0.0000000</XCEN>
    <YCEN>0.0000000</YCEN>
    <history>
    FITSHEAD2STRUCT run at: Tue Jun  1 14:07:45 2021
    </history>
    <comment>
    FITS (Flexible Image Transport System) format is defined in 'Astronomy
    and Astrophysics', volume 376, page 359; bibcode: 2001A&amp;A...376..359H
    This FITS file may contain long string keyword values that are
    continued over multiple keywords.  The HEASARC convention uses the &amp;
    character at the end of each substring which is then continued
    on the next keyword which has the name CONTINUE.
    FITSHEAD2STRUCT
    </comment>
    </fits>
    <helioviewer>
    <HV_ROTATION>0.00000</HV_ROTATION>
    <HV_JP2GEN_VERSION>0.8</HV_JP2GEN_VERSION>
    <HV_JP2GEN_BRANCH_REVISION>No valid revision number found. Bazaar not installed? Using HV_WRITTENBY manually included revision number: 84 [2011/01/10, https://launchpad.net/jp2gen] : % SPAWN: Error managing child process.:  No such file or directory</HV_JP2GEN_BRANCH_REVISION>
    <HV_HVS_DETAILS_FILENAME>hvs_version5.pro</HV_HVS_DETAILS_FILENAME>
    <HV_HVS_DETAILS_FILENAME_VERSION>5.0</HV_HVS_DETAILS_FILENAME_VERSION>
    <HV_COMMENT>JP2 file created locally at Lockheed LMSAL using hv_aia_list2jp2_gs2 at Tue Jun  1 14:07:45 2021.
    Contact Helioviewer LMSAL Franchise (slater@lmsal.com) for more details/questions/comments regarding this JP2 file.
    HVS (Helioviewer setup) file used to create this JP2 file: hvs_version5.pro (version 5.0).
    FITS to JP2 source code provided by ESA/NASA Helioviewer Project [contact the Helioviewer Project at webmaster@helioviewer.org][NASA-GSFC] and is available for download at https://launchpad.net/jp2gen.
    Please contact the source code providers if you suspect an error in the source code.
    Full source code for the entire Helioviewer Project can be found at https://launchpad.net/helioviewer.</HV_COMMENT>
    <HV_SUPPORTED>TRUE</HV_SUPPORTED>
    </helioviewer>
    </meta>
```

</details>

The structure of the JPEG2000 header is
```
<meta>
 <fits>
 .
 .
 .
 </fits>
 <helioviewer>
 .
 .
 .
 </helioviewer>
</meta>
```
Helioviewer depends on information in the `<fits>...</fits>` header to position images. The `<helioviewer>...</helioviewer>` enclosure can be used to store provenance and data processing information as needed. The `<helioviewer>` keyword is also used by SunPy to distinguish the JPEG2000 image from its source FITS file. Helioviewer.org also allows viewing the full FITS metadata in case users are interested in more specific details. Having the full header means if there is an update to take advantage of other features present in the header, the information will already be present in the header.

In case the header is missing some fields required by Helioviewer, this is a list of required values:

| FITS Key | Description |
|----------|-------------|
| DSUN_OBS or DSUN | Distance between the observer and the sun, in meters |
| SOLAR_R or RADIUS  | Width of the sun's radius in the image, in pixels. If either of these keywords are not in the header then Helioviewer searches for the RSUN_ARC keyword. The Sun's radius in image pixels is then calculated as RSUN_ARC/CDELT. |
| NAXIS1   | Image width in pixels |
| NAXIS2   | Image height in pixels |
| CRPIX1 / CRPIX2   | x,y pixel coordinate of the reference pixel measured from the bottom left of the image. Can be outside of the image |
| CRVAL1 / CRVAL2   | HPC coordinate of the reference pixel in arcseconds |
| CDELT1 / CDELT2   | Area represented by the pixel in arcseconds per pixel. Often called Image Scale. Helioviewer requires CDELT1 == CDELT2 (This is an open issue, we need to remove this requirement) |
| TELESCOP | Name of the observatory i.e. SDO, SOHO, Hinode |
| DETECTOR | Detector used to create the image i.e C2/C3 for LASCO or COR1, COR2 for STEREO. |
| INSTRUME | Instrument of the observatory used to create the image i.e. EIT, MDI for SOHO or AIA, HMI for SDO. |
| DATE-OBS | Date and time the image was taken |