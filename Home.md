# Repository Packages

This repository contains three `ngen` namespace packages supporting [NextGen](https://github.com/noaa-owp/ngen)

- [`ngen.config`](https://github.com/NOAA-OWP/ngen-cal/tree/master/python/ngen_conf):
  Library for validating and programmatically interacting with NextGen configuration files.
- [`ngen.cal`](https://github.com/NOAA-OWP/ngen-cal/tree/master/python/ngen_cal):
  Library and cli tool for calibrating NextGen Model formulations.
- [`ngen.init_config`](https://github.com/NOAA-OWP/ngen-cal/tree/master/python/ngen_init_config): 
  Library for serializing, deserializing, and validating common configuration formats (i.e. `yaml`, `toml`, `namelist`).

`ngen.cal` depends on `ngen.config` and is used to process NextGen configuration files required to run NextGen during the calibration loop.
`ngen.init_config` provides additional functionality to `ngen.config` allowing the serialization and deserialization of [pydantic](https://docs.pydantic.dev/latest/) 
data models via various possible [BMI](https://bmi-spec.readthedocs.io/en/latest/) initialization file formats, e.g. namelists, ini, and yaml.
