# Building pyswmm for M1/M2 Chipsets

pyswmm relies on swmm-python for interfacing with swmm's engine. To build pyswmm for M1/M2 macs, we will have to first build a swmm-python wheel and install it. The following instructions outline the steps of building swmm-python wheels.

1. Install build dependencies 

we will use `homebrew` to install `swig` and `ninja`. If you don't have `homebrew` installed, refer to https://brew.sh. 
Once it is installed, run the following commands.

```bash
brew install ninja
brew install swig
```

2. Clone `swmm-python`

```bash
git clone https://github.com/pyswmm/swmm-python
cd swmm-python
git submodule update --init --recursive
```

We will use a Python virtual environment for building swmm-python wheel. If you using a global Python, feel free to ignore the following steps.

```bash
python3.10 -m venv venv
```
Swap in with your version of Python :). 

You will have to use the latest version of `cmake` in `build-requirements.txt`.
Change `cmake        == 3.21` to `cmake        >= 3.21`

In `swmm-python/swmm-toolkit/setup.py`, update this

```python
elif platform_system == "Darwin":
    cmake_args = ["-GNinja",f"-DCMAKE_OSX_DEPLOYMENT_TARGET:STRING=10.9"]
```

with the following,
```python
elif platform_system == "Darwin":
    version = platform.mac_ver()[0]
    cmake_args = ["-GNinja",f"-DCMAKE_OSX_DEPLOYMENT_TARGET:STRING={version}"]
```

```bash
source venv/bin/activate
cd swmm-toolkit
python -m pip install -r build-requirements.txt
```
