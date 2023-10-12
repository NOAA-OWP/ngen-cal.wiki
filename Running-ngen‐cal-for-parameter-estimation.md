After [installing the package](https://github.com/NOAA-OWP/ngen-cal/wiki/Installing-ngen%E2%80%90cal), you can run the package's main entrypoint.  If you installed ngen-cal in a virtual environment, make sure you activate that environment first.

```sh
python -m ngen.cal config.yaml
```

# Calibration Configuation
ngen-cal requires a single argument to run.  This is a yaml configuration file that configures the calibration options and environment.

An [example configuration file](https://github.com/NOAA-OWP/ngen-cal/blob/master/python/example_config.yaml) is available on the ngen-cal repository. In this example file, comment blocks explain the various options.

These options are also described in the [[Configuration Options]] wiki page.

> **Note**
> This package has not been updated to use the latest hydrofabric geopackages yet, see [issue #65](https://github.com/NOAA-OWP/ngen-cal/issues/65).

# Prerequisites

A local build/install of the ngen model engine is required.  See [this guide](https://github.com/NOAA-OWP/ngen/wiki/Building) for more information.

# Initial Configuration
> **Warning**
> TODO