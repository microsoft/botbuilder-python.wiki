To build the SDK:
- Install [Git](https://git-scm.com/downloads)
- Install [Python 3.6.4](https://www.python.org/downloads/)

Python “Virtual Environments” allow Python packages to be installed in an isolated location for a particular application, rather than being installed globally, as such it is common practice to use them. Click [here](https://packaging.python.org/tutorials/installing-packages/#creating-virtual-environments) to learn more about creating _and activating_ Virtual Environments in Python. 

Clone a copy of the repo:
```bash
git clone https://github.com/Microsoft/botbuilder-python.git
```
Change to the SDK's directory:
```bash
cd botbuilder-python
```

You will need the following 3 packages installed in your environment:
- [botframework-connector](https://pypi.org/project/botframework-connector/)
- [botbuilder-core](https://pypi.org/project/botbuilder-core/)
- [botbuilder-schema](https://pypi.org/project/botbuilder-schema/)

To use a local copy of the SDK you can link to these packages with the pip -e option. 

```bash
pip install -e ./libraries/botframework-connector
pip install -e ./libraries/botbuilder-schema
pip install -e ./libraries/botbuilder-core
```

### Running the Echo bot sample

Check out the [home page](https://github.com/Microsoft/botbuilder-python/wiki) for the source code to run the echo-bot! 

### Unit Tests
Run the `run-tests.cmd` script from the `botbuilder-python` directory. This installs the Unit Tests requirements and runs them.

This script executes the following commands:
```bash
pip install -r .\libraries\botframework-connector\tests\requirements.txt

pytest
```

This is the expected output:
```bash
============================= test session starts =============================
platform win32 -- Python 3.6.4, pytest-3.4.0, py-1.5.2, pluggy-0.6.0
rootdir: C:\projects\botbuilder-python, inifile:
plugins: cov-2.5.1
...
```

