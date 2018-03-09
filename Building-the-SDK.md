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

Use the `build-all.cmd` script to install the packages for local development. Using the -e option on the pip install tells pip to create virtual links between the package source code directories, this makes it significantly easier to debug and test changes you are making.

This script executes the following commands:
```bash
pip install botframework-connector
pip install botbuilder-core
pip install botbuilder-schema
```

You can alternatively build the wheel packages. You may decide to do this inside your Virtual Environment, though in this particular case it is often fine to do this globally.

```bash
pip install wheel
```

Ensure [setuptools](https://pypi.python.org/pypi/setuptools) and [wheel](https://pypi.python.org/pypi/wheel) are up to date by running the following command:

```bash
python -m pip install --upgrade pip setuptools wheel
```

Now inside your Virtual Environment you can create the wheel files and publish them. Inside each library directory you should execute:

```bash
python setup.py bdist_wheel
```

This will create the wheel file in a sub-directory called dist. You can install the wheel as follows (here using a particular version of the botbuilder-core package as an example):

```bash
pip install dist\botbuilder_core-4.0.0a0-py3-none-any.whl
```

Verify that the dependencies were installed by running the command '**pip list**' in your terminal, which will display the dependencies installed to your virtual environment.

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

### Resources
[botframework-connector](https://pypi.org/project/botframework-connector/)
[botbuilder-core](https://pypi.org/project/botbuilder-core/)
[botbuilder-schema](https://pypi.org/project/botbuilder-schema/)