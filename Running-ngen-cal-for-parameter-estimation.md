After [installing the package](https://github.com/NOAA-OWP/ngen-cal/wiki/Installing-ngen%E2%80%90cal), you can run the package's main entrypoint.  If you installed ngen-cal in a virtual environment, make sure you activate that environment first.

```sh
python -m ngen.cal config.yaml
```

# Calibration Configuation
ngen-cal requires a single argument to run.  This is a yaml configuration file that configures the calibration options and environment.

An [example configuration file](https://github.com/NOAA-OWP/ngen-cal/blob/master/python/example_config.yaml) is available on the ngen-cal repository. In this example file, comment blocks explain the various options.

These options are also described in the [[Configuration Options]] wiki page.

> **Note**
> This package has not been updated to use the latest hydrofabric geopackages yet, see [issue #65](https://github.com/NOAA-OWP/ngen-cal/issues/65).  Some [helper code](https://github.com/NOAA-OWP/ngen/blob/3c1c8e81148c7db8865a88a3e7c4c284f9a535f4/utilities/hydrofabric_test/test_ngen.py) exists in various places on the ngen repository that may help in converting geopackage to geojson inputs. The relevant functionality are these two functions.  You can copy this to a file, `convert_hydrofab.py` and install geopandas in your virtual environment to use it (`pip install geopandas`)
```python
import geopandas as gpd
import pandas as pd
from pathlib import Path
import sys

def make_x_walk(hydrofabric):
    """

    Args:
        hydrofabric (_type_): _description_
    """
    attributes = gpd.read_file(hydrofabric, layer="flowpath_attributes").set_index('id')
    x_walk = pd.Series( attributes[ ~ attributes['rl_gages'].isna() ]['rl_gages'] )

    data = {}
    for wb, gage in x_walk.items():
        data[wb] = {'Gage_no':[gage]}
    import json
    with open('crosswalk.json', 'w') as fp:
        json.dump(data, fp, indent=2)

def make_geojson(hydrofabric: Path):
    """Create the various required geojson/json files from the geopkg

    Args:
        hydrofabric (Path): path to hydrofabric geopkg
    """
    try:
        catchments = gpd.read_file(hydrofabric, layer="divides")
        nexuses = gpd.read_file(hydrofabric, layer="nexus")
        flowpaths = gpd.read_file(hydrofabric, layer="flowpaths")
        #edge_list = pd.DataFrame(gpd.read_file(hydrofabric, layer="flowpath_edge_list").drop(columns='geometry'))
        make_x_walk(hydrofabric)
        catchments.to_file("catchments.geojson")
        nexuses.to_file("nexus.geojson")
        flowpaths.to_file("flowpaths.geojson")
        #edge_list.to_json("flowpath_edge_list.json", orient='records', indent=2)
    except Exception as e:
        print(f"Unable to use hydrofabric file {hydrofabric}")
        print(str(e))
        raise RuntimeError

if __name__ == "__main__":
    make_geojson(sys.argv[1])
```

# Prerequisites

A local build/install of the ngen model engine is required.  See [this guide](https://github.com/NOAA-OWP/ngen/wiki/Building) for more information.

We will use a test hydrofabric from the ngen test data for this example.  Supporting [data can be found on the ngen repository](https://github.com/NOAA-OWP/ngen/tree/master/data/gauge_01073000).  Follow [this link](https://download-directory.github.io/?url=https%3A%2F%2Fgithub.com%2FNOAA-OWP%2Fngen%2Ftree%2Fmaster%2Fdata%2Fgauge_01073000) to download an archive of the ngen subtree.

# Initial Configuration
Create a working directory, e.g. `mkdir calibration` and copy the example_config.yaml into your working directory.  Also copy the archive data we just downloaded to this working directory and extract it.
```sh
mv ~/Downloads/NOAA-OWP\ ngen\ master\ data-gauge_01073000.zip .
unzip NOAA-OWP\ ngen\ master\ data-gauge_01073000.zip
rm NOAA-OWP\ ngen\ master\ data-gauge_01073000.zip
```

We need to edit the following keys in the `model` section of the calibration configuration.
- realization -- this should be the path to the ngen realization we want to calibrate
  We can start with the one copied from the ngen repo.
  ```sh
     cp example_bmi_multi_realization_config_w_routing.json realization.json
  ```
  Then edit the realization for your system:
  ```json
   
  ```
  You will need to point the `library_file` to your local build of the CFE library, and the `forcing::path` to the forcing data used for the calibration.

- catchments -- the catchments.geojson hydrofabric file
- nexus -- the nexus.geojson hydrofabric file
- crosswalk -- the crosswalk hydrofabric file
