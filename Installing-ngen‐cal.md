# Installing the calibration package

The following directions assume a minimal python 3.8 version.

## From Local Source

```sh
git clone https://github.com/NOAA-OWP/ngen-cal
cd ngen-cal
mkdir venv
python3 -m venv ./venv
source ./venv/bin/activate
pip install python/ngen-cal
```

## Install From Remote Source

```sh
mkdir venv
python3 -m venv ./venv
source ./venv/bin/activate
pip install "git+https://github.com/noaa-owp/ngen-cal@master#egg=ngen_cal&subdirectory=python/ngen_cal"
```

## As a python dependency in another project
In a `requirements.txt` file, you can add
```
git+https://github.com/noaa-owp/ngen-cal@master#egg=ngen-config&subdirectory=python/ngen_conf
git+https://github.com/noaa-owp/ngen-cal@master#egg=ngen-cal&subdirectory=python/ngen_cal
```

## Use in setup.cfg
```cfg
install_requires =
    ngen_cal @ git+https://github.com/noaa-owp/ngen-cal@master#egg=ngen_cal&subdirectory=python/ngen_cal
```

