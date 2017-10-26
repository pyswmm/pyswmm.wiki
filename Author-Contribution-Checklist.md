### Tools

The PySWMM project leverages tools shipped with the Anaconda framework - Mainly `CIOCHECK` which checks code quality formatting.  

### Contribution Checklist

* For starters, if your contribution includes additions to the [SWMM-API](https://github.com/OpenWaterAnalytics/Stormwater-Management-Model), it is a good practice to work to get that pull request approved before finalizing the PySWMM Wrapped Functions.

1) Raise an issue on the [Issues](https://github.com/OpenWaterAnalytics/pyswmm/issues) tab to describe the new features you are proposing to add. This is a good place to discuss where this contribution fits into the PySWMM framework.
2) After completing your code, look around and make sure your work fits the *general theme*.
3) Add new tests to ensure your feature is working. Once you write additional tests, in the main PySWMM directory, run `pytest` or `py.test` on the command line.  This will provide pass/fail details of your new tests.
4) Run ciocheck -> `ciocheck pyswmm -dt` on the command line in the main PySWMM directory.  This will most likely adjust formats, strip trailing white spaces, and others.
5) Update and run the shell script inside of `tools/update-authors.sh` to update the AUTHORS file.  If you cannot claim copy-right on your contributions, you should make sure your name gets added to the correct location in the AUTHORS file.
6) **TEMPORARY STEP UNTIL UPDATED** If your contribution depends on having the new SWMM binaries, please fetch the new binaries from [Anaconda - OWA](https://anaconda.org/OWA/libswmm/files) and place them in the respective folders. Windows is only supported on **32-bit** architecture.
7) Submit your pull request to the relevant branch pertaining to your work. Also reference the issue that you raised in step 1.
8) There might be comments, suggestions, questions.  We're all working together to produce cohesive and high-quality software.  If anything feels offensive, please refer to the [Code of Conduct](https://github.com/OpenWaterAnalytics/pyswmm/blob/master/CODE_OF_CONDUCT.md).