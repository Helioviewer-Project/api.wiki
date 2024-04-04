# 1. Gather Information
You will need to know the following things about your new datasource:

* A URL to the web directory that contains the jp2 images OR have the jp2 images in a local folder.
* All the different measurements provided by the new source
* The exact source name

## 1.a. Getting the exact source name
This is the name that the data ingestion scripts will see when importing the jp2 image. To get the exact name, download a jp2 for each new measurement, and execute `<api>/management/data/get_jp2_info.py <jp2 file>`

NOTE: This script requires a connection to the Helioviewer database, so it should be executed within a Helioviewer server environment.
If you're using the docker compose environment, then execute this within the helioviewer-cli container. Inside the
container, source the python virtual environment via `source ~/venv/bin/activate`. This script lives in `~/api/management/data`.

This will print the information found in the FITS header which is needed for data ingestion. For example, for EUI HRI 1216, it prints the following

```
observatory: Solar_Orbiter
instrument: EUI
detector: HRI_LYA
measurement: 1216
```

These are the values that must be set in the `datasource_property` table for data ingestion to work.

## 1.b Custom Labels

The default `observatory`, `instrument`, `detector`, `measurement` covers the hierarchy for many data sources,
but it doesn't cover all of them. For example, the RHESSI instrument uses `observatory`, `energy band`, `reconstruction method` instead.

To enable custom fields, you must enable the pipeline to extract your desired labels from the jp2 metadata by updating `jp2parser.py:JP2parser:getData`. For reference, RHESSI is handled by adding extra processing. pseudocode below:

```
def getData():
  ...
    if image["observatory"] == "RHESSI":
      execute rhessi specific processing
  ...

def _process_rhessi_extras(...):
  add energy band to the data dictionary.
  add reconstruction method to the data dictionary.
```

Then in `jp2.py:insert_images`, update the processing to read your labels.
This function reads the fields returned by `jp2parser`'s `getData()`.

```
if img["observatory"] == "RHESSI":
  leafs = ["observatory", "energy_band", "reconstruction_method"]
```

# 2. Create Datasource IDs
The first step is to create new ids for each measurement. Update `<api>/install/helioviewer/db.py:create_datasource_table` with the new data source.

If you already have a database instance running, then also insert that new data source into the existing datasources table. Create a sql file with the insert statement in `<api>/install/database` to help mirrors easily update their database.

TODO: Still need to understand layeringOrder, sourceIdGroup, and displayOrder. For now just set:
- layeringOrder to 1
- sourceIdGroup to ''
- displayOrder to 0
- Set enabled to 0

# 3. Create datasource properties
Each new data source created in step 2 need fields added to the `datasource_property` table. This is the text that will show up in the UI. Typically this will use uiOrder 1, 2, 3, 4 in the form Observatory, Instrument, Detector, Measurement. All of this information can be gathered with information in section 1.a. If you're using custom fields, the `name` field can be used to set the label, and the
`fitsName` field should match the value read from a jp2 file for your custom label.

Add these property insertions to the sql file created in section 2.

`name` Is the display name that will be shown in the web application
`fitsName` Is the value in the image metadata used for data ingestion
`description` should be the expanded name of the acronym.
`uiOrder` is the order the dropdowns should appear.

# 4. Add a Server Description
The server description points Helioviewer to the URL used for downloading images for the new datasource. It lives in `<api>/helioviewer/hvpull/servers`. Refer to other server definitions in that folder for implementation details.

After defining the server definition, you must update `daemon.py` with the new server in the `get_servers()` function. This simply returns a dictionary in the form `{filename: server_class}`, add your new filename, classname pair to the dictionary.

The `filename` mentioned above is the name that will be used for the `-d server` parameter in downloader.py.

# 5 Add Image to API
The API backend needs to know how to handle the new image type. Therefore a new class must be defined in `<api>/src/Image/ImageType`. The new image should have a class name of `Image_ImageType_xxxImage`. Use `EUIVImage.php` as your starting point as its the simplest form of image source.

In the constructor you must set a color table (see 5.b) and you must define the `getWaterMarkName()` function.

In this context, `$uiLabels` is an array of Observatory, Instrument, Detector, Measurement in the form:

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

# 5.b.
You will also need to create color tables for the image. For this you will need to work with Jack and/or Bogden to gather information about the desired colors. There may be some manual effort here. For EUI I was given a text file describing the RGB colors that I needed to convert into the png usable for helioviewer. If you have a text file with the RGB values available, you may use `<api>/scripts/gen_color_tables/gen_color_table.php` to create the png.

When you have the appropriate color pngs in `<api>/docroot/resources/images/color-tables`, then program your `***Image.php` class to return the appropriate color table.

# 6 Test
That's all that needs to be done. Test downloader.py and make sure that the downloader is able to parse files from the new server. Then check Helioviewer to verify how the images are displayed.

# Troubleshooting
This section details problems that have been observed when trying to add new image sources.

## Bad Date Format
Seen when attempting to add Solar Orbiter data to Helioviewer.
```
ValueError: time data 'solo_L3_eui-fsi174-i' does not match format '%Y_%m_%d__%H_%M_%S'
```

At the time of writing `daemon.py` assumed the first 20 characters of the filename contain the date. That is not the case for Solar Orbiter images. To work around this, the server definitions have been updated with a function `get_datetime_from_file` which can be used to override this behavior. If this function is not defined, then the old behavior will be used. Otherwise, you must implement your own time parser in the server definition by implementing a function named `get_datetime_from_file` for this. See `solar_orbiter.py` for details.

## Missing Database Values
If you get a `KeyError` in `jp2.py:insert_images` it is most likely because some field is missing from the database.

The error looks like this:
```
    source = source[str(img[leaf])]
KeyError: '304'
```

If you see this, check the file that it's failing on, and refer to section 1.a. for details on what to add to the database.