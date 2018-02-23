To build the SDK:
- Install [Git](https://git-scm.com/downloads)
- Install [Python 3.6.4](https://www.python.org/downloads/)

> **Note**: Before installing the SDK and Unit Tests requirements, it is recommended to install a [Virtual Environments](http://docs.python-guide.org/en/latest/dev/virtualenvs/) manager to keep your system clean. 

[Click here](https://packaging.python.org/tutorials/installing-packages/#creating-virtual-environments) to learn more about creating virtual environments in python. 

Install wheel: 

```bash
pip install wheel
```

Ensure [setuptools](https://pypi.python.org/pypi/setuptools) and [wheel](https://pypi.python.org/pypi/wheel) are up to date by running the following command:

```bash
python -m pip install --upgrade pip setuptools wheel
```

Clone a copy of the repo:
```bash
git clone https://github.com/Microsoft/botbuilder-python.git
```
Change to the SDK's directory:
```bash
cd botbuilder-python
```

Use the `build-all.cmd` script to install the SDK.

This script executes the following commands:
```bash
cd .\libraries\botbuilder-schema\
python .\setup.py bdist_wheel
pip install .\dist\microsoft_botbuilder_schema-4-py2.p3-none-any.whl
cd ..\botframework-connector\
python .\setup.py bdist_wheel
pip install .\dist\microsoft_botframework_connector-3-py2.py3-none-any.whl
cd ..\botbuilder\
python .\setup.py bdist_wheel
pip install .\dist\microsoft_botbuilder-4.0.0a0-py3-none-any.whl
```
Verify that the dependencies were installed by running the command '**pip list**' in your terminal, which will display the dependencies installed to your virtual environment. 

### Running the Echo bot sample

Check out the [home page](https://github.com/Microsoft/botbuilder-python/wiki) for the source code to run the echo-bot! 

### Unit Tests
Use the `run-tests.cmd` script to install the Unit Tests requirements and run them.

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